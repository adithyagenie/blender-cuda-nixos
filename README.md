# Blender with CUDA, OptiX, and DLSS for Nix

This flake provides Blender with CUDA and OptiX acceleration on `x86_64-linux`.
GitHub Actions builds the packages and publishes them to Cachix so you can install them without compiling Blender from source.

## Choose a build

| Flake output | Blender build |
| --- | --- |
| `blender-with-cuda` or `blender-with-cuda-stable` | NixOS 26.11 |
| [`blender-with-cuda-unstable`](#blender-dlss) | `nixos-unstable` with DLSS viewport denoising |

## Installation

Configure the binary cache:

```bash
cachix use adithyagenie

# Stable (NixOS 26.11)
nix run 'github:adithyagenie/blender-cuda-nixos#blender-with-cuda'

# Unstable
nix run 'github:adithyagenie/blender-cuda-nixos#blender-with-cuda-unstable'
```

Alternatively, add these settings to your NixOS configuration:

```nix
{
  nix.settings = {
    extra-substituters = [ "https://adithyagenie.cachix.org" ];
    extra-trusted-public-keys = [ "adithyagenie.cachix.org-1:h6BSMboeVfxyrULWuRQqAyweo4AJRATekb88xotfQwc=" ];
  };
}
```

### Nix flake integration

Add this repository to your `flake.nix` inputs and choose an output from the
table. The example installs the stable build.

```nix
{
  inputs = {
    blender-cuda.url = "github:adithyagenie/blender-cuda-nixos";
  };

  outputs = { self, nixpkgs, blender-cuda, ... }: {
    nixosConfigurations.my-machine = nixpkgs.lib.nixosSystem {
      modules = [
        ({ pkgs, ... }: {
          environment.systemPackages = [
            blender-cuda.packages.${pkgs.stdenv.hostPlatform.system}.blender-with-cuda

            # Or use the unstable build.
            # blender-cuda.packages.${pkgs.stdenv.hostPlatform.system}.blender-with-cuda-unstable
          ];
        })
      ];
    };
  };
}
```

<a id="blender-dlss"></a>
## Blender 5.3+ with DLSS

The `blender-with-cuda-unstable` output includes NVIDIA’s signed DLSS runtime, so you don’t need to set `__NV_SIGNED_LOAD_CHECK=none`.
This is the only functional difference from that of nixpkgs blender.
