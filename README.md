# yume-kitty

This is a realization of my personal theme *yume* (Japanese for *dream*) for [Kitty Terminal](https://sw.kovidgoyal.net/kitty/).

## Preview

![full-theme.png](./assets/full-theme.png)

![cmatrix.png](./assets/cmatrix.png)

## Installation

### Nix Flake

```nix
{
    description = "My nix flake";

    inputs = {
        nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
        
        home-manager = {
            url = "github:nix-community/home-manager";
            inputs.nixpkgs.follows = "nixpkgs";
        };
       
        yume-kitty.url = "github:kytnacode/yume-kitty"; 
    };

    outputs = {yume-kitty, home-manager, nixpkgs, ...}: let 
        system = "x86_64-linux";
        pkgs = nixpkgs.legacyPackages.${system};
    in {
        # As a standalone home manager configuration.
        homeConfigurations.diana-cavendish = home-manager.lib.homeManagerConfiguration {
            inherit pkgs system;

            configuration = {pkgs, ...}: {
                # ...

                # Downloads to $XDG_CONFIG_HOME/kitty/yume.conf, you can change it to any other location accessible from kitty.conf.
                xdg.configFile."kitty/yume.conf".source = yume-kitty.kitty;
            };

            # ...
        };

        # As a NixOS module.
        nixosConfigurations.my-system = nixpkgs.lib.nixosSystem {
            inherit system;

            modules = [
                # ...
                
                home-manager.nixosModules.home-manager
                {
                    # ...

                    # Downloads to $XDG_CONFIG_HOME/kitty/yume.conf, you can change it to any other location accessible from kitty.conf.
                    xdg.configFile."kitty/yume.conf".source = yume-kitty.kitty;      
                }
            ];
        };
    };
}
```

### Manual

Download [yume.conf](./yume.conf) and put it in any location accessible by `kitty.conf` (on Linux it may be `~/.config/kitty/yume.conf`).

## Usage

Just include it in your `kitty.conf`:

```kitty
include ./yume.conf # If installed in the same directory as `kitty.conf`.
```

## License

See [LICENSE.txt](./LICENSE.txt).
