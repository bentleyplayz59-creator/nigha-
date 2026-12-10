# Bentley Makeover


<p align="center">
  <img src="https://img.shields.io/badge/BentleyPlayz-Creator-8B5CF6?style=for-the-badge" alt="BentleyPlayz Creator" />
  <img src="https://img.shields.io/badge/Stardew%20Valley-1.6-2EA44F?style=for-the-badge" alt="Stardew Valley 1.6" />
  <img src="https://img.shields.io/badge/SMAPI-4.x-2563EB?style=for-the-badge" alt="SMAPI 4.x" />
  <img src="https://img.shields.io/github/actions/workflow/status/bentleyplayz59-creator/nigha-/main.yml?branch=main&style=for-the-badge&label=build" alt="Build status" />
</p>

<p align="center">
  <a href="https://nightly.link/bentleyplayz59-creator/nigha-/workflows/main/main/BentleyMakeover%201.0.0.zip"><img src="https://img.shields.io/badge/DOWNLOAD-Experimental%20Build-16A34A?style=for-the-badge&logo=githubactions" alt="Download latest experimental artifact" /></a>
  <a href="https://github.com/bentleyplayz59-creator/nigha-/releases"><img src="https://img.shields.io/badge/RELEASES-GitHub-7C3AED?style=for-the-badge&logo=github" alt="GitHub Releases" /></a>
  <a href="https://discord.gg/g88sJZpdq9">Discord Support</a>
</p>

> **Template/experimental status:** The manifest still uses placeholder author and UniqueID values. Replace those with a unique identity before publishing this as an official mod. Do not install this alongside another copy with the same Bentley Makeover name until its identity is corrected.

A standalone SMAPI mod for **Stardew Valley 1.6+** that transforms your farmer into a custom aesthetic configuration using a single console command.

## Features
- Registers the console command: `bentley_makeover`
- Checks for active save states to prevent code crashes.
- Instantly configures:
  - **Hairstyle**: 15
  - **Hair Color**: Pastel Blonde (RGB: 255, 220, 130)
  - **Shirt**: Shirt And Tie `(S)1123`
  - **Pants**: Relaxed Fit Pants `(P)12`
  - **Hat**: Top Hat `(H)10`

## Build Instructions

### Prerequisites
- [.NET 6.0 SDK](https://dotnet.microsoft.com/download/dotnet/6.0)
- Stardew Valley 1.6 installed on your PC or Android build environment.

### Compiling Locally
1. Clone this repository to your computer.
2. Open your terminal or command prompt in the root repository folder.
3. Run the following command:
   ```bash
   dotnet build --configuration Release
   ```
4. The mod will automatically compile and package itself inside the `_releases` folder due to the custom `Directory.Build.props` structure. If your local Stardew Valley game path is standard, the build workflow will deploy it directly to your `Mods` folder.
