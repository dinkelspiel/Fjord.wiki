# Initialization

## Install SDL2

### Windows

[SDL2](https://www.libsdl.org/release/SDL2-2.0.16-win32-x64.zip)
[SDL2_Image](https://www.libsdl.org/projects/SDL_image/release/SDL2_image-2.0.5-win32-x64.zip)
[SDL2_TTF](https://www.libsdl.org/projects/SDL_ttf/release/SDL2_ttf-2.0.15-win32-x64.zip)
[SDL2_Mixer](https://www.libsdl.org/projects/SDL_mixer/release/SDL2_mixer-2.0.4-win32-x64.zip)

### Ubuntu

`sudo apt-get install libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev libsdl2-mixer-dev`

### Arch Linux

`sudo pacman -S sdl2 sdl2_image sdl2_ttf sdl2_mixer`

## Using DLLs

#### Build Fjord

(Make sure you have .NET 6.0 installed)

Launch your terminal emulator of choice in an empty folder and run 
```
git clone https://github.com/willmexe/Fjord.git &&
cd Fjord && 
git submodule init && 
git submodule update &&
dotnet restore &&
dotnet build
```

#### Download Fjord

If you don't want to build Fjord then you can always get the same dll from the releases tab on the github.

### Setup project

run 
```
git clone https://github.com/willmexe/FjordTemplate &&
cd FjordTemplate &&
dotnet run
```

or if you want to use your own dll add
```
  <ItemGroup>
    <Reference Include="Fjord">
      <HintPath>bin/Debug/net6.0/Fjord.dll</HintPath>
    </Reference>
  </ItemGroup>
```
to your .csproj this will load the dll if put in the ./bin/Debug/net6.0/ directory

Now you have a functioning Fjord project!

## Understanding Resources

The second part is the resources

The resource folder is specified with `game.set_resource_folder(string folder);`.
Resources are kept in your specified resource folder.

Assetpacks have a structure of:
* `[asset_pack]/assets/images/` for images
* `[asset_pack]/assets/sounds/` for sounds
* `[asset_pack]/assets/fonts/` for fonts
* `[asset_pack]/data/lang/` for language files
* `[asset_pack]/data/tilemaps/` for tilemaps

Assetpacks are loaded using the `game.set_asset_pack(string asset_pack);` function.