# Windows NativeAOT C# exports

This fork adds an opt-in **Windows-only, release-only** export mode that compiles
the game's C# assembly with .NET NativeAOT. The exported game contains **no IL**,
so ILSpy/dnSpy cannot decompile the game logic.

NativeAOT is not a silver bullet: native code can still be analyzed with Ghidra/IDA,
and secrets embedded in the client can still be extracted. Anything that must stay
secret belongs on a server.

## What was changed

| File | Change |
| --- | --- |
| `modules/mono/mono_gd/gd_mono.cpp` | Detects NativeAOT exports (`.godot_nativeaot` marker, with a fallback) and loads the native game library **before** probing for a system .NET runtime. |
| `modules/mono/editor/GodotTools/GodotTools/Export/ExportPlugin.cs` | Adds the `dotnet/native_aot` export option (Windows), cleans the publish directory, strips PDBs, fails closed if the output is still managed IL, and filters linker artifacts. `dotnet/include_debug_symbols` now defaults to **false** (existing presets keep their saved value). |
| `modules/mono/editor/GodotTools/GodotTools/Build/BuildManager.cs` | Passes `GodotNativeAot=true` to `dotnet publish`. |
| `modules/mono/editor/Godot.NET.Sdk/Godot.NET.Sdk/Sdk/Sdk.props` | For Windows `ExportRelease`, enables `PublishAot`, `NativeLib=Shared`, `SelfContained`, `StripSymbols` and disables PDBs. |
| `modules/mono/editor/Godot.NET.Sdk/Godot.NET.Sdk/Sdk/Sdk.targets` | Roots the game assembly and Godot glue for trimming, and writes the `.godot_nativeaot` marker into the publish output. |
| `platform/windows/export/export_plugin.cpp` | Skips code-signing files that are not PE images (the NativeAOT marker, `.json`, PDBs), which signtool rejects. |

The marker path is `data_<Project>_windows_<arch>/.godot_nativeaot` when
`dotnet/embed_build_outputs` is off, or the same path inside the PCK/cache when it
is on.

## Verified behavior

The NativeAOT mechanism was validated on Windows with .NET SDK 10.0.402 and
Visual Studio 2022:

- `PublishAot=true` + `NativeLib=Shared` on a library project produces a native
  `<Name>.dll` with no CLR header (ILSpy cannot open it).
- The generated `[UnmanagedCallersOnly(EntryPoint = "godotsharp_game_main_init")]`
  method is exported from that DLL.
- The `.godot_nativeaot` marker is written into the publish output.
- ILCompiler emits a native `.pdb` even when `DebugType=None`/`StripSymbols=true`;
  the export plugin deletes it before packaging.

## Requirements

- Windows 10/11, x86_64.
- .NET SDK **8.0** (Godot 4.7 targets `net8.0`). Newer SDKs work if the `net8.0`
  targeting/runtime packs are available. Validated with SDK 10.0.402.
- **MSVC build tools** (`link.exe`). NativeAOT on Windows needs the Visual Studio
  C++ toolchain, even if Godot itself was built with MinGW.
- NuGet access during publish: `PublishAot` restores `Microsoft.DotNet.ILCompiler`
  automatically. If your machine is fully offline, NativeAOT cannot be built.
- Godot built with `module_mono_enabled=yes`.

> The game project itself does not need any NuGet packages, but the Godot .NET SDK
> and the AOT toolchain packages are restored by `dotnet publish`.

## Build the engine

Install SCons first (the repo currently has no local SCons):

```bat
pip install scons
```

Build the editor and the release template. Both must be built from this source,
because the engine loader and the editor's export plugin changed together.

MSVC:

```bat
scons platform=windows arch=x86_64 target=editor module_mono_enabled=yes
scons platform=windows arch=x86_64 target=template_release module_mono_enabled=yes
```

MinGW (if that is your toolchain):

```bat
scons platform=windows arch=x86_64 use_mingw=yes target=editor module_mono_enabled=yes
scons platform=windows arch=x86_64 use_mingw=yes target=template_release module_mono_enabled=yes
```

The build also packs the modified `Godot.NET.Sdk`. If your game project still
resolves the old SDK from the NuGet cache, clear it or bump the package version:

```bat
dotnet nuget locals all --clear
```

## Export

1. Project → Export → **Windows Desktop**.
2. In the **.NET** section:
   - **Native AOT** = on.
   - **Include Debug Symbols** = off.
   - **Embed Build Outputs** = optional:
     - off (default): publish output is placed in
       `data_<Project>_windows_x86_64/` next to the executable;
     - on: publish output goes into the PCK and is extracted to the user cache at
       first launch.
3. Export a **release** build. Debug exports intentionally stay managed.

## Verify

In the publish directory:

```powershell
Get-ChildItem "data_MyGame_windows_x86_64"

# Must exist (native DLL, not a .NET assembly):
#   MyGame.dll
#   .godot_nativeaot
# Must NOT exist:
#   GodotSharp.dll
#   *.pdb
```

Check that the entry point is exported:

```bat
dumpbin /exports "data_MyGame_windows_x86_64\MyGame.dll" | findstr godotsharp_game_main_init
```

Try to open `MyGame.dll` in ILSpy. It should be rejected as a native image.

To disable, uncheck **Native AOT** and re-export; the managed path is unchanged.

## Troubleshooting

- `link.exe not found` / `MSB6006: link.exe exited with code 1`
  Install Visual Studio Build Tools with the **Desktop development with C++**
  workload.
- `NETSDK1047` / missing `win-x64` runtime pack
  Install the .NET 8 SDK (or the .NET 8 runtime/targeting packs).
- `error IL3050` / `RequiresDynamicCode`
  Some code uses reflection or runtime code generation that NativeAOT cannot
  compile. Add the offending type/assembly to `TrimmerRootAssembly`, or fall back
  to the managed export for that part.
- Runtime: `NativeAOT marker found, but the game library could not be loaded`
  Check the DLL bitness, that `godotsharp_game_main_init` is exported, and that
  any native dependencies are present next to it.
- The game starts but scripts are missing
  The source-generated `GodotPlugins.Game.Main` or the script types were trimmed.
  Make sure the game project uses the modified SDK (`Godot.NET.Sdk`) and that
  `<TrimmerRootAssembly Include="$(TargetName)" />` is in effect.

## Limitations

- Windows release exports only. Editor builds, debug exports, Android, iOS, Linux
  and macOS are unchanged.
- NativeAOT has no `Assembly.Location`, and reflection on non-rooted types fails.
  Test `GD.Load<T>`, serializers and any `Activator.CreateInstance` usage.
- Native code is harder to decompile than IL, but it is still reversible. Do not
  put API keys, entitlement checks or economy logic in the client.

set SCRIPT_AES256_ENCRYPTION_KEY=b1052e00b4d42b84a8a4bcbc885aa531759b9500cbdb547d50ef1aac16539799

 bin\godot.windows.editor.x86_64.mono.console.exe --headless --generate-mono-glue modules\mono\glue

python modules\mono\build_scripts\build_assemblies.py --godot-output-dir=./bin --godot-platform=windows

scons platform=windows target=template_debug module_mono_enabled=yes -j24
   scons platform=windows target=template_release module_mono_enabled=yes -j24
