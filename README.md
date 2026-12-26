# HomeStorageServer

**A private, LAN-first file server designed to run on Windows hardware you control.**

This repository publishes the public project website. It is a showcase and documentation site, not the Django application and not a hosted file-storage service.

## Project website

Once GitHub Pages is enabled, the public site will be available at:

**https://xai-bjr.github.io/Public-HomeStorageServer/**

- [Open the project overview](index.html)
- [Read the public architecture, security and deployment notes](docs/index.html)

## What the application is designed to do

HomeStorageServer is a browser-based file manager intended for a small trusted home network. The separately maintained application uses Django and is designed to run on Windows as a Waitress-hosted service.

The planned feature set includes authenticated file and folder management; uploads, downloads, folder archives, rename, copy, move and delete; SQLite-backed account, session, metadata and activity records; and file content stored on a configured local volume.

## Important release boundary

This is the **public website repository only**. The Django application, Windows service implementation, installer scripts and detailed operator instructions remain in the private [HomeStorageServer implementation repository](https://github.com/xai-bjr/HomeStorageServer).

This public repository does not contain household files, credentials, private IP addresses, local hostnames, database files, application logs or deployment secrets. No server installer or precompiled Windows executable is distributed here.

The application is not represented as a fully validated production deployment. Before using it for important files, the Windows installation, account model, network restrictions, HTTPS configuration, backup and restore process must be tested on the actual host.

## Security limitations

- The intended scope is a trusted private LAN, not direct public-internet exposure.
- All authenticated users currently share one storage area; per-user folder ACLs are not implemented.
- Default HTTP does not encrypt traffic in transit.
- The application does not encrypt file content or SQLite data at rest.
- There is no bundled malware scanner or file-content detector.
- Backups should be stored on a physically separate device and periodically restored in a test.

Read [the public security and operational notes](docs/index.html#security) before considering deployment.

## Windows deployment readiness

The private application must be installed and validated on its Windows host separately from this public website. Before using real data, prepare a supported Windows 11 Pro host, Python 3.12+, a mounted storage volume, a trusted Private network profile and a stable LAN address. Follow the private operator instructions for the actual installation, then test service startup, authentication, large-file operations, HTTPS, and a full backup restore to a separate physical device. The public website repository does not contain the server installer.

Read the [public getting-started and acceptance checklist](docs/index.html#getting-started).

## Publishing this site

The repository includes a GitHub Actions Pages workflow. In repository settings:

1. Open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. The workflow in `.github/workflows/pages.yml` publishes after pushes to `main`, or when manually started from the Actions tab.

The workflow deploys only this static website. It does not deploy or run the private Django application.

## Project ownership

HomeStorageServer is an independent project maintained under **TechValorPK**.
