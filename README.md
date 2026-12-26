<h1 align="center">[OUTDATED] AdorableAssets</h1>

> **⚠️ Deprecated and outdated.** This project has known bugs that are not fixed. Please do not use it.

<p align="center">A growing collection of Unity systems and tools by <a href="https://github.com/RayanYousef">Rayan Yousef</a>.</p>

---

This repository is a Unity project that doubles as a monorepo for several independent UPM packages. Each package lives under `Assets/AdorableAssets/<PackageName>/` with its own `package.json`, asmdef, README, and samples, and is installable into any other Unity project via a Package Manager Git URL with a `?path=` suffix.

## Packages

| Package | Description | Version | Install URL |
|---------|-------------|---------|-------------|
| [MVVM-Unity](Assets/AdorableAssets/MVVM-Unity/README.md) | Model-View-ViewModel framework with one-way data binding | 0.0.2 | `https://github.com/RayanYousef/AdorableAssets-Outdated.git?path=Assets/AdorableAssets/MVVM-Unity` |

## Installing a package

In your consumer Unity project:

1. Open **Window > Package Manager**.
2. Click **+ > Add package from git URL…**.
3. Paste the install URL from the table above.
4. (Optional) Pin a specific version by appending `#<package>/v<version>`, e.g. `#mvvm/v0.0.2`.

Each package's own README has its full usage guide.

## Repository layout

```
AdorableAssets/                       <-- this Unity project (the monorepo)
├── Assets/
│   └── AdorableAssets/
│       └── MVVM-Unity/         <-- one UPM package per subfolder
│           ├── package.json
│           ├── MVVM/Scripts/...
│           └── Samples~/...
├── Packages/                   <-- Unity Package Manager manifest
└── ProjectSettings/            <-- Unity project settings
```

Future systems are added as sibling folders under `Assets/AdorableAssets/`, each with the same shape.

## Versioning

Each package is versioned independently using prefixed Git tags:

- `mvvm/v0.0.2` — MVVM-Unity 0.0.2
- `<package>/v<x.y.z>` — convention for future packages

This lets consumers pin specific versions per package via the `#tag` suffix on the install URL.

## Development

Open the project folder in Unity (2021.3 or newer). Edit any package in place under `Assets/AdorableAssets/`. To experience a package the way a consumer would, install it into a separate test project using its install URL.

## License

See each package's own `LICENSE.md` for license terms.
