# RayTracer3D

A historical Windows/C++ ray-tracing experiment containing a rendering library and a Win32 display application.

## Structure

- `RayTraceW32/` — the ray-tracing implementation
- `RTWindow/` — Win32 application and rendering window
- `RayTracer.sln` — Visual Studio solution

## Build

Open `RayTracer.sln` in a compatible Visual Studio version and build the solution. The project files target an older Visual C++ toolchain, so migration may be required before they build with a current compiler.

## Status

Educational prototype last developed in 2016. It has no automated tests, packaged assets, or supported release. Preserve it as reference code rather than production rendering software.
