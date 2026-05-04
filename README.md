# unbelivable

<details><summary>before</summary>

```shell
> glmark2                                                                                                                                           ✔  5s  
=======================================================
    glmark2 2023.01
=======================================================
    OpenGL Information
    GL_VENDOR:      Intel
    GL_RENDERER:    Mesa Intel(R) HD Graphics 630 (KBL GT2)
    GL_VERSION:     4.6 (Compatibility Profile) Mesa 26.0.2-arch1.1
    Surface Config: buf=32 r=8 g=8 b=8 a=8 depth=24 stencil=0 samples=0
    Surface Size:   800x600 windowed
=======================================================
[build] use-vbo=false: FPS: 3290 FrameTime: 0.304 ms
[build] use-vbo=true: FPS: 3805 FrameTime: 0.263 ms
[texture] texture-filter=nearest: FPS: 3549 FrameTime: 0.282 ms
[texture] texture-filter=linear: FPS: 3504 FrameTime: 0.285 ms
[texture] texture-filter=mipmap:^C
> prime-run glmark2                                                                                                                            INT ✘  41s  
=======================================================
    glmark2 2023.01
=======================================================
    OpenGL Information
    GL_VENDOR:      NVIDIA Corporation
    GL_RENDERER:    NVIDIA GeForce GTX 1050 Ti/PCIe/SSE2
    GL_VERSION:     4.6.0 NVIDIA 580.159.03
    Surface Config: buf=32 r=8 g=8 b=8 a=8 depth=24 stencil=0 samples=0
    Surface Size:   800x600 windowed
=======================================================
[build] use-vbo=false: FPS: 4016 FrameTime: 0.249 ms
[build] use-vbo=true: FPS: 4768 FrameTime: 0.210 ms
[texture] texture-filter=nearest: FPS: 4648 FrameTime: 0.215 ms
[texture] texture-filter=linear: FPS: 4724 FrameTime: 0.212 ms
[texture] texture-filter=mipmap: FPS: 4725 FrameTime: 0.212 ms
```
</details>

<details><summary>after</summary>

```shell
> glmark2-egl                                                                                                                                            1 ✘ 
=======================================================
    glmark2 2023.01
=======================================================
    OpenGL Information
    GL_VENDOR:      NVIDIA Corporation
    GL_RENDERER:    NVIDIA GeForce GTX 1050 Ti/PCIe/SSE2
    GL_VERSION:     4.6.0 NVIDIA 580.159.03
    Surface Config: buf=32 r=8 g=8 b=8 a=8 depth=24 stencil=0 samples=0
    Surface Size:   800x600 windowed
=======================================================
[build] use-vbo=false:^[[3;5~ FPS: 10836 FrameTime: 0.092 ms
[build] use-vbo=true: FPS: 18597 FrameTime: 0.054 ms
[texture] texture-filter=nearest: FPS: 16628 FrameTime: 0.060 ms
[texture] texture-filter=linear: FPS: 16497 FrameTime: 0.061 ms
[texture] texture-filter=mipmap: FPS: 16838 FrameTime: 0.059 ms
[shading] shading=gouraud: FPS: 15631 FrameTime: 0.064 ms
=======================================================
                                  glmark2 Score: 15836 
=======================================================
> glmark2-es2                                                                                                                                      ✔  58s  
=======================================================
    glmark2 2023.01
=======================================================
    OpenGL Information
    GL_VENDOR:      NVIDIA Corporation
    GL_RENDERER:    NVIDIA GeForce GTX 1050 Ti/PCIe/SSE2
    GL_VERSION:     OpenGL ES 3.2 NVIDIA 580.159.03
    Surface Config: buf=32 r=8 g=8 b=8 a=8 depth=24 stencil=0 samples=0
    Surface Size:   800x600 windowed
=======================================================
[build] use-vbo=false: FPS: 10954 FrameTime: 0.091 ms
[build] use-vbo=true: FPS: 18403 FrameTime: 0.054 ms
[texture] texture-filter=nearest: FPS: 16614 FrameTime: 0.060 ms
[texture] texture-filter=linear:^C
> glmark2                                                                                                                                      INT ✘  34s  
=======================================================
    glmark2 2023.01
=======================================================
    OpenGL Information
    GL_VENDOR:      NVIDIA Corporation
    GL_RENDERER:    NVIDIA GeForce GTX 1050 Ti/PCIe/SSE2
    GL_VERSION:     4.6.0 NVIDIA 580.159.03
    Surface Config: buf=32 r=8 g=8 b=8 a=8 depth=24 stencil=0 samples=0
    Surface Size:   800x600 windowed
=======================================================
[build] use-vbo=false: FPS: 11187 FrameTime: 0.089 ms
[build] use-vbo=true: FPS: 18498 FrameTime: 0.054 ms
[texture] texture-filter=nearest: FPS: 16539 FrameTime: 0.060 ms
[texture] texture-filter=linear: FPS: 16548 FrameTime: 0.060 ms
```
wayland...

```shell
> glmark2-es2-wayland                                                                                                     ✔ 
=======================================================
    glmark2 2023.01
=======================================================
    OpenGL Information
    GL_VENDOR:      Intel
    GL_RENDERER:    Mesa Intel(R) HD Graphics 630 (KBL GT2)
    GL_VERSION:     OpenGL ES 3.2 Mesa 26.0.6-arch1.1
    Surface Config: buf=32 r=8 g=8 b=8 a=8 depth=24 stencil=0 samples=0
    Surface Size:   800x600 windowed
=======================================================
[build] use-vbo=false: FPS: 3260 FrameTime: 0.307 ms
[build] use-vbo=true: FPS: 3244 FrameTime: 0.308 ms
[texture] texture-filter=nearest: FPS: 3200 FrameTime: 0.313 ms
[texture] texture-filter=linear: FPS: 3166 FrameTime: 0.316 ms
[texture] texture-filter=mipmap:^C FPS: 3164 FrameTime: 0.316 ms
=======================================================
                                  glmark2 Score: 3205 
=======================================================
> prime-run glmark2-es2-wayland                                                                                   ✔  41s  
=======================================================
    glmark2 2023.01
=======================================================
    OpenGL Information
    GL_VENDOR:      NVIDIA Corporation
    GL_RENDERER:    NVIDIA GeForce GTX 1050 Ti/PCIe/SSE2
    GL_VERSION:     OpenGL ES 3.2 NVIDIA 580.159.03
    Surface Config: buf=32 r=8 g=8 b=8 a=8 depth=24 stencil=0 samples=0
    Surface Size:   800x600 windowed
=======================================================
[build] use-vbo=false: FPS: 504 FrameTime: 1.986 ms
[build] use-vbo=true: FPS: 481 FrameTime: 2.080 ms
[texture] texture-filter=nearest:^C FPS: 508 FrameTime: 1.971 ms
=======================================================
                                  glmark2 Score: 496 
=======================================================
```
</details>

my xorg config (manjaroo, dont use mhwd, pls..)
```conf
Section "OutputClass"
	Identifier "nvidia"
	MatchDriver "nvidia-drm"
	Driver "nvidia"
	Option "AllowEmptyInitialConfiguration"
	Option "SLI" "Auto"
	Option "BaseMosaic" "on"
	Option "PrimaryGPU" "yes"
EndSection

Section "ServerLayout"
	Identifier "layout"
	Option "AllowNVIDIAGPUScreens"
	Option "PrimaryGPU" "yes"
EndSection
```
