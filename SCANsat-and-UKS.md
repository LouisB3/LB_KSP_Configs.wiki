Stock KSP has only one resource to extract (Ore), but UKS has nearly a dozen. The stock planetary overlays and narrow band scanner are generally sufficient when you’re only trying to find abundances for one or two resources, but not the ten or so that would-be Kolonists have to worry about. That’s where SCANsat comes in.

[SCANsat](https://github.com/S-C-A-N/SCANsat) is primarily a mod with realistic scanning mechanics for people who want more detail than the abstracted stock scanning system. That’s fine, but if you care about that you’re probably already using it - if not, you’ll still want its map display and export functions so you can keep track of which resources are where without driving yourself crazy by taking notes by hand.

We can combine the stock scanning system with SCANsat’s map displays mostly just by tweaking the SCANsat settings. In the [Resource Settings](https://github.com/S-C-A-N/SCANsat/wiki/SCANsat-Resource-Settings) window:

- Make sure “disable stock scanning” is not checked
- Keep “instant resource scan” checked, and use the survey scanner dish to do its scan from polar orbit
- Keep “resource biome lock” checked, and make sure that you’re sending down surface scanners to do ground analyses in each biome
- Keep “requires narrow band scanner” checked, and keep a NBS in low polar orbit
- By reducing the interpolation value and/or increasing the map height, you can get a higher-resolution map (though it will take longer to render)

By using these settings in conjunction with mouseovers in SCANsat’s [maps](https://github.com/S-C-A-N/SCANsat/wiki/SCANsat-Resource-Tools), you can get fine-grained accurate readings for each resource anywhere on the surface. You can also export maps to view with external programs, so you can mark up which areas have which resource combinations. If you do so, you may want to bump up the map width in the [main settings window](https://github.com/S-C-A-N/SCANsat#top-15-settings-menu).

SCANsat can also display slope, altimetry, and biome maps, though you’ll have to use its custom scanning modules to gather the data first. We get all of that information for “free” in mods like KER or MechJeb, so I don’t feel too guilty about “cheating” by adding all scanner functions to the stock scanner, including a wide field of view for extra-rapid scans, using [a custom ModuleManager patch](https://github.com/LouisB3/LB_KSP_Configs/blob/master/SCANsat_Cheat.cfg).