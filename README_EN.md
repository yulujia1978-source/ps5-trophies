# PSN Trophies · PS5 Trophies

[简体中文](README.md) | **English**

Read local trophies on a jailbroken PS5 and view them through a browser on your phone or computer. No PSN login is required. Trophies are neither modified nor unlocked.

Author: **snkwz** · Current version: **v0.2.3** · GPL-3.0-or-later

## Features

- Displays PS5 games for which trophies have been earned, organized by local user, including trophy records retained after games are uninstalled.
- View game covers, trophy names and descriptions, grades, unlock status, timestamps, groups, and completion progress.
- Game search, trophy filtering and sorting, and personal trophy statistics.
- Three themes: deep blue glow, PSN light, and minimal dark. The browser remembers your selection.
- Return directly to the home page from any page. The header displays the actual running version.
- Launching a newer version automatically requests the previous version to shut down; the web interface automatically reconnects after disconnection.
- For a uniquely identifiable and verifiable standard Payload Manager installation, the service automatically exits when the corresponding ELF is deleted.

## Usage

1. Obtain `releases/ps5-trophies-v0.2.3.elf`.
2. On a PS5 environment that supports payload execution and permits access to local trophy directories, import and launch the ELF using Payload Manager.
3. Connect your phone or computer to the same local network and open the following address in your browser:

   ```text
   http://YOUR_PS5_LOCAL_IP:6082
   ```

4. Select a user and a game to view trophies. Click Refresh to reload the records.

The web interface is embedded in the ELF, so no additional web files need to be copied. The plugin does not automatically register itself to start at boot.

## Updating and Stopping

For a normal update, simply import and launch the newer version. The plugin requests a graceful shutdown of the previous version and waits for up to 15 seconds without forcibly killing the process. Launching the same version again or downgrading will not interrupt the current service.

After upgrading to a version with automatic reconnection for the first time, manually refresh the web page once. From then on, the page automatically refreshes when the running version or session changes.

To stop manually, create an empty file at `/data/ps5-trophies/STOP`. Restarting the console also stops the service.

Automatic shutdown on deletion is enabled only when the installation location, standard filename, metadata, and ELF identity can all be uniquely verified at startup. Deletion monitoring is disabled for unverified locations, but automatic takeover when launching a newer version remains supported.

## Supported Features and Known Issues

- Currently supports native PS5 Trophy2 records. PS4 backward-compatible games are not yet supported.
- User nicknames and images depend on local system services, files, and access permissions. If unavailable, user IDs or default icons are displayed.
- Unrecognized unlock statuses are displayed as unknown rather than locked. The corresponding completion percentages are not displayed.
- Progress is calculated using trophy points. When additional content is included, percentages may differ from official trophy group percentages.
- No screenshot or video uploads, cloud synchronization, or online PSN features.
- The web interface has no account authentication and is intended for use on trusted local networks.
- **There have been reports of turbo functionality failing and games or consoles freezing when running alongside a turbo plugin. Compatibility is still under investigation.** v0.2.3 does not imply that this issue has been fixed.

Users have verified console-side reading, access from phones and computers, and the trophy game list in earlier versions. Update handover, shutdown on deletion, and reconnection in v0.2.3 have passed computer-side testing, but further testing on actual consoles is still needed.

## Logs

| File | Description |
|---|---|
| `/data/ps5-trophies/startup.txt` | Most recent startup/shutdown results; `watch=enabled` indicates that deletion monitoring is enabled |
| `/data/ps5-trophies/users.log` | User service return codes |
| `/data/ps5-trophies/icons.log` | Sources used to locate game covers |

When reporting an issue, include the running version, firmware, loading environment, reproduction steps, and relevant logs. Before sharing, remove any user IDs you do not wish to disclose.

## Local Testing and Web Interface Preview

Requires a host C compiler, make, Python 3, and Node.js 18+.

```sh
make test
python3 tests/fixtures.py build/fixture
./build/trophy-server "$PWD/build/fixture" 6082
```

Open `http://127.0.0.1:6082/` to verify that synthetic data can be read, or `http://127.0.0.1:6082/?demo=1` to preview the interface. Test data is explicitly labeled on the page.

`releases/网页演示.html` can be opened directly in a browser without a PS5. It demonstrates the interface only and uses fictional data.

## Building the PS5 ELF

Requires PS5 Payload SDK v0.42, a compatible Clang/LLD toolchain, and `llvm-config`. You can use an existing SDK installation or download the pinned version:

```sh
bash tools/setup-sdk.sh
make LLVM_CONFIG=/absolute/path/to/llvm-config
```

If the SDK is already installed:

```sh
make PS5_PAYLOAD_SDK=/absolute/path/to/ps5-payload-sdk LLVM_CONFIG=/absolute/path/to/llvm-config
```

The script verifies the SHA-256 checksum of the SDK download. The SDK and build tools are not included in the repository. See the [official repository](https://github.com/ps5-payload-dev/sdk) for SDK installation instructions.

The build output is `releases/ps5-trophies-v0.2.3.elf`. The front end is re-embedded by `tools/embed.py`; the generated `payload/assets.h` does not need to be committed to the repository.

## Project Structure

- `payload/`: Read-only trophy parsing, user nicknames, image reading, HTTP service, and lifecycle management.
- `web/`: Web interface source code, with no third-party front-end runtime dependencies.
- `tools/`: SDK download and verification, web interface embedding, and standalone demo generation.
- `tests/`: Automated tests and synthetic fixture generators. No trophy data from users' consoles is included.
- `releases/`: Current version ELF, checksums, and offline demo.

## References and License

The file format is based on references from [PS5-Suite](https://github.com/manos555555/PS5-Suite/tree/9aebf59fa756dd2b7e86987debf1e72520a3c43d). The project is built using the [PS5 Payload SDK](https://github.com/ps5-payload-dev/sdk). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [LICENSE](LICENSE) for details.
