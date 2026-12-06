# Symmaries Guide (Windows)

## Overview

You will use **Symmaries**, a static security analysis tool, to generate security summaries for a Java application. The analysis is performed inside a Docker container, so there is no need to install or compile Symmaries manually.

This guide help you:
- Build the Symmaries Docker image.
- Run security analyses on Java applications.
- Understand the purpose of RIFL specifications and security stubs.
- Generate and inspect `.secsum` security summary files.
- Run analyses on your own Java projects.

## Prerequisites

- Docker Desktop installed.
- Linux containers enabled.
- Repository stored on a local drive (e.g., C:\Projects\standalone-symmaries).

## Step 1: Start Docker

Open Docker Desktop and wait until:

```text
Engine running
```
Or
```powershell 
docker desktop start 
docker context use desktop-linux
```


Verify installation:

```powershell
docker version
```

- `docker version` displays the Docker Client and Docker Engine versions.
- If both Client and Server information appear, Docker is running correctly.


## Step 2: Build the Docker Image

```powershell
docker build -t symmaries-toolchain:binary .
```

- `docker build` creates a Docker image.
- `-t symmaries-toolchain:binary` assigns a name and tag to the image.
- `.` tells Docker to use the current directory as the build context.

## Step 3: Verify Installation

```powershell
docker run --rm symmaries-toolchain:binary --help
```

- `docker run` starts a container.
- `--rm` automatically removes the container when it exits.
- `--help` displays the Symmaries help information.

## Run the Example Analysis

Remove previous output:

```powershell
Remove-Item -Recurse -Force ".\Example2\Syrs" -ErrorAction SilentlyContinue
```

- `Remove-Item` deletes files or folders.
- `-Recurse` deletes all contents within the directory.
- `-Force` removes hidden or read-only files.
- `-ErrorAction SilentlyContinue` suppresses errors if the directory does not exist.

Set analysis path:

```powershell
$AliasingPath = (Resolve-Path ".\Example2").Path
```

- `$AliasingPath` is a PowerShell variable.
- `Resolve-Path` converts a relative path into a full Windows path.
- `.Path` extracts the path string.

Run analysis:

```powershell
docker run --rm `
  --mount "type=bind,src=$AliasingPath,dst=/test" `
  symmaries-toolchain:binary `
  /test/program.jar `
  -ss /test/rifl.xml `
  -o /test/Syrs
```

| Component | Purpose |
|-----------|---------|
| `docker run` | Start a new container |
| `--rm` | Remove container after execution |
| `--mount` | Mount a local folder into the container |
| `src=$AliasingPath` | Local Windows project folder |
| `dst=/test` | Folder location inside the container |
| `symmaries-toolchain:binary` | Docker image name |
| `/test/program.jar` | Java application to analyse |
| `-ss /test/rifl.xml` | Sources and sinks specification |
| `-o /test/Syrs` | Output directory |

**Note:** The backtick character (`) allows a PowerShell command to continue onto the next line.

Expected output:

```text
Running JSymCompiler frontend
...
JSymCompiler frontend completed

Running generated Symmaries command
...
Symmaries command completed

JSymCompiler and Symmaries analysis completed successfully
```

Inspect results:

```powershell
Get-ChildItem ".\Example2\Syrs\Meth" -Filter "*.secsum" |
Select-Object Name, Length
```

- `Get-ChildItem` lists files in a folder.
- `-Filter "*.secsum"` shows only Symmaries summary files.
- `|` passes results to another command.
- `Select-Object Name, Length` displays only the file name and size.


## Running Your Own Analysis

```powershell
$ProjectPath = (Resolve-Path ".\MyProject").Path
```

```powershell
docker run --rm `
  --mount "type=bind,src=$ProjectPath,dst=/test" `
  symmaries-toolchain:binary `
  /test/myapp.jar `
  -ss /test/rifl.xml `
  -tf /test/all.secstubs `
  -o /test/Syrs
```

## Common Options for Symmaries

```text
-o <dir>          Output directory
-ss <file>        Sources/Sinks XML
-tf <file>        Security-summary stub; repeatable
-cp <path>        Extra classpath entry
-ap <dir>         Android platforms root for APK input
-analysis <kind>  Analysis mode
+taints           Shortcut for TAINT analysis
-heapdom <kind>   Heap domain
-all              Include all packages
-mvnbuild         Build Maven projects before analysis
-pkg              Include selected packages
-exclClass        Exclude classes
-exclMeth         Exclude methods
-libs             Analyse dependencies
```

If `-o` is omitted, the container follows JSymCompiler's default and uses `<input parent>/Syrs`.

## Troubleshooting

### Docker Not Running

```text
Cannot connect to the Docker daemon
```

Start Docker Desktop and verify with:

```powershell
docker version
```

### No Output Generated

Verify:

- program.jar exists.
- rifl.xml exists.
- Docker image built successfully.
- The bind mount path is correct.

