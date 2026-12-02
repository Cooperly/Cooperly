hi! I'm `void` (always lowercase, preferred name). you may know me by my brand name `Cooperly` or `CooperlyTV`.

I have a bit of experience primarily in [C#](https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/overview), [Nix](https://nix.dev), [Kotlin](https://kotlinlang.org), and a few other languages to a much lesser extent. you might recognize me for creating niche mods for various indie titles (notably [PEAK](https://store.steampowered.com/app/3527290/PEAK/) and [Stardew Valley](https://store.steampowered.com/app/413150/Stardew_Valley/)) and modded game servers (notably Protobit [Minecraft](https://www.minecraft.net) and [Protobit](https://protobit.space) [Rust](https://store.steampowered.com/app/252490/Rust/) that really push the limits of their respective games without requiring any client-side modifications.

I'm a [NixOS user](https://github.com/Cooperly/NixOS) and can perform server administration tasks across various configurations, as well as hardware and software deployment.

# notable projects

## game servers

- [Protobit](https://protobit.space)
  - modded community server for the video game [Rust](https://rust.facepunch.com/) with a lot of in-house mods and quality-of-life additions.
  - similar to how I handled Protobit Vanilla+, I primarily worked on the initial release and marketing, slowly shifting towards PR and a support developer role later on.
- Protobit Vanilla+ (fka Beeper-MC)
  - NOTE: this project was retired in August 2025 due to the lack of motivation among the remaining contributors after many left for their own reasons.
  - modded server for the video game [Minecraft](https://minecraft.net) that was packed with content without requiring client-side mods, which isn't common in the survival space. it also had a lively and active community for most of its lifespan.
  - I was a core contributor to this project and was mostly the sole person responsible for the initial release, gameplay, and lore. I slowed down heavily on changes afterwards but still did PR and some texturing work.
- V2
  - NOTE: this project has not been released to the public, and I'm not certain whether it ever will be.
  - modded server for the video game [Minecraft](https://minecraft.net) that tries to replicate what V+ did but on some serious steroids by ditching the [Spigot API](https://hub.spigotmc.org/javadocs/spigot/) in favor of [Quilt](https://quiltmc.org/en/) and using [Polymer](https://modrinth.com/mod/polymer) to create custom server-side content. this allows for so much more freedom and content as modded blocks and entities can now be properly registered on the server, still without requiring any client-side mods.

## mods
- [NameTagModifier](https://github.com/Cooperly/PEAK-NametagModifier) with [3.5k downloads](https://thunderstore.io/c/peak/p/Cooperly/NametagModifier/) ([PEAK](https://store.steampowered.com/app/3527290/PEAK/))
  - the first and simplest mod for the game that allows you to change the visibility distance and angle of nametags.
- [SimpleUnlocker](https://github.com/Cooperly/PEAK-SimpleUnlocker) with [26k downloads](https://thunderstore.io/c/peak/p/Cooperly/SimpleUnlocker/) ([PEAK](https://store.steampowered.com/app/3527290/PEAK/))
  - not the first unlocker mod for unlocking everything locked behind progression (like Ascents, Cosmetics, etc) within the game, but the least disruptive and simplest. unlike other mods at the time, it doesn't break achievements or require multiple separate mods to actually unlock every piece of content.
- [RemoteSplitScreen](https://github.com/Cooperly/RemoteSplitScreen) ([Stardew Valley](https://github.com/Cooperly/RemoteSplitScreen))
  - the first mod (as far as I know) for the game that allows you to use split-screen when playing Online Co-Op, even when you're not the host. (with some caveats)
  - I didn't bother to publish this to a mod platform for some reason. maybe I will when I get back into this game.

## other
- [NixOS Config](https://github.com/Cooperly/NixOS)
  - fully fledged NixOS config so I can have a **really really nice** declarative system that I can easily change or revert for gaming or work. You can learn from it, take inspiration from it, or, hell, use it (with MODIFICATIONS or it won't work) as a template for your own config!
- [v2flags](https://github.com/Cooperly/v2flags)
  - some Java flags I worked on for Protobit Vanilla+, revolving around using ZGC (default for Minecraft now), [GraalVM](https://www.graalvm.org/), and probably a bunch of boilerplate with some useful flags sprinkled in if I'm gonna be honest lmao
- [dotfiles](https://github.com/Cooperly/dotfiles)
  - NOTE: superseded by my [NixOS Config](https://github.com/Cooperly/NixOS) with [home-manager](https://github.com/nix-community/home-manager)! when I push it to GitHub...
  - really basic dotfiles for my niri and waybar (somewhat inspired by [GNOME](https://www.gnome.org/)) setup for others to use as a baseline, with some terminal theming sprinkled in. It's primarily centered around every app taking full focus with no obstructions, with unlimited horizontal space (for the same type of applications) and vertical space (for workspaces) to switch applications quickly without having to mess with floating windows, while keeping things organized.
- [NSC-Forked](https://github.com/Cooperly/NSC-Forked)
  - a fork of NullscapeShopCalculator with changes to make it easier to play runs my way.
- [HRTW-InvalidFix](https://github.com/Cooperly/HRTW-InvalidFix)
  - fixes a bug in HeartRateToWeb preventing watches from sending bogus data if it fails to get a heart rate.
- VRChat avatars
  - for both myself and others, so I got quite a bit of Unity and Blender experience, especially with my, uh, tough time with *cough cough* Quest optimization and having to decimate models by hand *cough cough*.
