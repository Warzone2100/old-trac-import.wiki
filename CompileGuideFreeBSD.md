= Warzone 2100 3.3.0+:=

## Installing dependencies
#### FreeBSD 11.2 / 12.0
```
pkg install -y git cmake ninja p7zip gettext qt5-core qt5-qmake qt5-buildtools qt5-widgets qt5-script png sdl2 openal-soft physfs libvorbis libtheora glew freetype2 harfbuzz rubygem-asciidoctor
```

## Compiling Warzone 2100
```
cmake '-H.' -Bbuild -DCMAKE_BUILD_TYPE=RelWithDebInfo -G"Ninja"
cmake --build build
```

[Category:Coding](https://github.com/Warzone2100/old-trac-import/wiki/Category:Coding#)
