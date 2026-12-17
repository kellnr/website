<script setup lang="ts">
import PageHeader from "../components/PageHeader.vue";
import { computed, ref } from "vue";
import CodeBlock from "../components/elements/CodeBlock.vue";
import TextBlock from "../components/elements/TextBlock.vue";
import TableBlock from "../components/elements/TableBlock.vue";
import SubHeader from "../components/elements/SubHeader.vue";
import MinorHeader from "../components/elements/MinorHeader.vue";
import MainHeader from "../components/elements/MainHeader.vue";
import CalloutBlock from "../components/elements/CalloutBlock.vue";
import ConfigCard from "../components/elements/ConfigCard.vue";
import ConfigGrid from "../components/elements/ConfigGrid.vue";
import TocList, { type TocItem } from "../components/elements/TocList.vue";
import DocSearch from "../components/elements/DocSearch.vue";
import { configGroups } from "../data/config-values";
import { KELLNR_IMAGE } from "../data/release";
import { useScrollSpy } from "../composables/useScrollSpy";

// Single source of truth for the on-page table of contents, rendered in both
// the desktop sidebar and the mobile collapsible navigation.
const toc: TocItem[] = [
  {
    label: "Installation",
    hash: "#installation",
    children: [
      { label: "Which Method?", hash: "#choose-method" },
      { label: "Docker", hash: "#docker-container" },
      { label: "Kubernetes (Helm)", hash: "#helm-chart" },
      { label: "Pre-built Binaries", hash: "#pre-built-binaries" },
      { label: "Install Script", hash: "#install-script" },
      { label: "Package Managers", hash: "#package-managers" },
      { label: "Build from Source", hash: "#build-from-source" },
      { label: "Verify Releases", hash: "#verify-releases" },
    ],
  },
  { label: "Uninstall", hash: "#uninstall" },
  {
    label: "Configuration",
    hash: "#configuration",
    children: [
      { label: "Config File", hash: "#config-file" },
      { label: "Environment Variables", hash: "#env-variables" },
      { label: "Config Values", hash: "#config-values" },
      { label: "Authentication", hash: "#authentication" },
      { label: "OAuth2/OIDC", hash: "#oauth2" },
      { label: "Crates.io Proxy Cache", hash: "#cratesio-proxy" },
      { label: "License Filter", hash: "#license-filter" },
      { label: "Minimum Release Age", hash: "#min-release-age" },
      { label: "Database Backend", hash: "#database" },
      { label: "Webhooks", hash: "#webhooks" },
      { label: "Toolchain Server", hash: "#toolchain" },
      { label: "Metrics", hash: "#metrics" },
    ],
  },
  {
    label: "Command Line Interface",
    hash: "#cli",
    children: [
      { label: "Start Command", hash: "#cli-start" },
      { label: "Config Command", hash: "#cli-config" },
      { label: "CLI Arguments", hash: "#cli-arguments" },
    ],
  },
  {
    label: "Configure Cargo",
    hash: "#configure-cargo",
    children: [
      { label: "Global Configuration", hash: "#global-config" },
      { label: "Per Project Configuration", hash: "#per-proj-config" },
      { label: "Pull & Push to Kellnr", hash: "#pull-publish-to-kellnr" },
      { label: "Crates.io Proxy Cache", hash: "#cratesio-proxy-cache" },
      { label: "Pull specific Crates", hash: "#pull-specific-crates" },
      { label: "Replace Crates.io", hash: "#replace-cratesio" },
    ],
  },
  {
    label: "Rustdoc",
    hash: "#rustdoc",
    children: [
      { label: "Crate Features", hash: "#rustdoc-features" },
      { label: "Manual Upload", hash: "#manual-rustdoc" },
    ],
  },
  { label: "Backup", hash: "#backup" },
];

const mobileNavOpen = ref(false);
const docContent = ref<HTMLElement | null>(null);
const tocSidebar = ref<HTMLElement | null>(null);

const tocIds = toc.flatMap((item) => [item, ...(item.children ?? [])]).map((item) => item.hash.slice(1));
const activeId = useScrollSpy(tocIds);
const activeHash = computed(() => (activeId.value ? `#${activeId.value}` : null));
</script>

<template>
  <div>
    <PageHeader title="Documentation" :breadcrumbs="[{ label: 'Kellnr', to: '/' }, { label: 'Documentation' }]" />

    <section class="page-content">
      <div class="container">
        <!-- Mobile TOC (collapsible, shown < 992px) -->
        <div class="toc-mobile">
          <button
            class="toc-mobile-toggle"
            type="button"
            :aria-expanded="mobileNavOpen"
            aria-controls="toc-mobile-panel"
            @click="mobileNavOpen = !mobileNavOpen"
          >
            <span><i class="mdi mdi-format-list-bulleted"></i> On this page</span>
            <i class="mdi" :class="mobileNavOpen ? 'mdi-chevron-up' : 'mdi-chevron-down'"></i>
          </button>
          <div v-show="mobileNavOpen" id="toc-mobile-panel" class="toc-mobile-panel">
            <DocSearch :content="docContent" @navigate="mobileNavOpen = false" />
            <nav aria-label="On this page">
              <TocList :items="toc" :active-hash="activeHash" @navigate="mobileNavOpen = false" />
            </nav>
          </div>
        </div>

        <div class="doc-layout">
          <!-- Sticky Sidebar TOC -->
          <aside ref="tocSidebar" class="toc-sidebar">
            <DocSearch :content="docContent" />
            <nav aria-labelledby="toc-title">
              <p id="toc-title" class="toc-title">On this page</p>
              <TocList :items="toc" :active-hash="activeHash" :scroll-container="tocSidebar" />
            </nav>
          </aside>

          <!-- Main Content -->
          <div ref="docContent" class="doc-content">
            <MainHeader id="installation" icon="download">Installation</MainHeader>
            <TextBlock>
              Kellnr can be installed in several ways. Use the table below to jump to the method that
              fits your use case, or read through the options one by one.
            </TextBlock>

            <SubHeader id="choose-method">Which Method?</SubHeader>
            <TextBlock>
              Not sure where to start? Pick the row that matches what you want to do.
            </TextBlock>
            <TableBlock>
              <thead>
                <tr>
                  <th scope="col">I want to…</th>
                  <th scope="col">Recommended method</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td>Quickly try out Kellnr</td>
                  <td><router-link to="#docker-container">Docker</router-link></td>
                </tr>
                <tr>
                  <td>Run Kellnr on Kubernetes</td>
                  <td><router-link to="#helm-chart">Kubernetes (Helm)</router-link></td>
                </tr>
                <tr>
                  <td>Run a standalone binary on Linux, Windows, or macOS</td>
                  <td><router-link to="#pre-built-binaries">Pre-built Binaries</router-link></td>
                </tr>
                <tr>
                  <td>Install on a Linux server as a systemd service</td>
                  <td><router-link to="#install-script">Install Script</router-link></td>
                </tr>
                <tr>
                  <td>Install through my distribution (Arch, NixOS, …)</td>
                  <td><router-link to="#package-managers">Package Managers</router-link></td>
                </tr>
                <tr>
                  <td>Build Kellnr from source</td>
                  <td><router-link to="#build-from-source">Build from Source</router-link></td>
                </tr>
              </tbody>
            </TableBlock>

            <SubHeader id="docker-container">Docker</SubHeader>
            <CalloutBlock variant="tip">
              Running Kellnr as a Docker container is the easiest way to get started — no further
              installation steps are required.
            </CalloutBlock>
            <TextBlock>
              You can find the latest version tag on the <a
                href="https://github.com/kellnr/kellnr/pkgs/container/kellnr">Kellnr
                images</a> page. There is a minimal image, which does not support building <i>rustdocs</i> with
              <i>kellnr</i>. However, uploading pre-built <i>rustdocs</i> is still possible. You find the minimal images
              here: <a href="https://github.com/kellnr/kellnr/pkgs/container/kellnr-minimal">Kellnr minimal images</a>.
            </TextBlock>
            <TextBlock>
              To build <i>rustdocs</i>, the standard image contains the Rust toolchain and the build tools that the
              build scripts of crates need, such as a C compiler, <i>clang</i> and <i>cmake</i>. They make the image
              large, and vulnerability scanners report many findings in these packages. If you do not need
              <i>rustdoc</i> builds, use the minimal image: it contains only Kellnr and a few runtime packages.
            </TextBlock>
            <TextBlock>
              The images of the latest release are rebuilt every week with the current base images and operating
              system packages, so security fixes arrive without a new Kellnr release. The rebuilt images carry the
              same version tags, contain the same Kellnr binary and are attested like the images built at the
              release. If you pin an image by its digest, update the digest to get the fixes.
              To check where an image comes from and what it contains, see
              <router-link to="#verify-releases">Verify Releases</router-link>.
            </TextBlock>

            <CodeBlock lang="bash">
              # Run Kellnr non-persistent for testing.
              # All data (crates, users) is deleted when the container terminates.
              docker run --rm -it \
              -p 8000:8000 \
              -e "KELLNR_ORIGIN__HOSTNAME=kellnr.example.com" {{ KELLNR_IMAGE }}

              # To persist all data (crates, users), mount a volume into the container.
              docker run --rm -it \
              -p 8000:8000 \
              -e "KELLNR_ORIGIN__HOSTNAME=kellnr.example.com" \
              -v $(pwd):/var/lib/kellnr {{ KELLNR_IMAGE }}
            </CodeBlock>

            <TextBlock>
              You may want to change the admin password used to log into
              the web-ui and the admin token, used by Cargo to authenticate to Kellnr. The <b>hostname</b> is, where
              Kellnr is reachable. If not set correctly, Cargo
              will not be able to publish crates to Kellnr. Defaults to <i>localhost</i>.<br />
              The values can be set with environment variables on the first start of Kellnr. If you ran
              the container with a mounted volume for persistence, all variables are ignored.
            </TextBlock>

            <TextBlock>
              <b>Container User</b><br />
              Both images run Kellnr as the unprivileged user <i>kellnr</i> (uid and gid <i>1000</i>). The
              entrypoint starts as root, installs custom CA certificates mounted to
              <i>/usr/local/share/ca-certificates</i> with <i>update-ca-certificates</i>, hands the data directory over
              to the <i>kellnr</i> user if any file in it is still owned by someone else (e.g. root-owned volumes
              of older images), and then drops its privileges. Existing volumes keep working without manual steps.
              <ul>
                <li>
                  To start the container directly as non-root, e.g. with <code>--user 1000:1000</code> or the
                  Kubernetes <i>runAsUser</i> setting, make sure the data directory is writable for that user. Custom
                  CAs mounted to <i>/usr/local/share/ca-certificates</i> are still trusted: the entrypoint builds a
                  combined CA bundle in a writable temporary location and points <code>SSL_CERT_FILE</code> and
                  <code>CARGO_HTTP_CAINFO</code> at it.
                </li>
                <li>
                  If the container starts as root but lacks the <i>CHOWN</i>, <i>SETUID</i> or <i>SETGID</i>
                  capabilities (e.g. because all capabilities are dropped), the entrypoint logs a warning and keeps
                  running as root instead of failing. Add these capabilities or run the container as non-root to get
                  rid of the warning.
                </li>
                <li>
                  In the full image, cargo uses <i>/home/kellnr/.cargo</i> as <code>CARGO_HOME</code>. The Rust
                  toolchain itself is read-only for the <i>kellnr</i> user.
                </li>
              </ul>
            </TextBlock>

            <CodeBlock lang="bash">
              # Run the container as non-root from the start
              docker run --rm -it \
              -p 8000:8000 \
              --user 1000:1000 \
              -e "KELLNR_ORIGIN__HOSTNAME=kellnr.example.com" \
              -v $(pwd):/var/lib/kellnr {{ KELLNR_IMAGE }}
            </CodeBlock>

            <SubHeader id="helm-chart">Kubernetes (Helm)</SubHeader>
            <TextBlock>
              The recommended way to install Kellnr on Kubernetes is with a Helm Chart. You can find the
              documentation for installing Kellnr with a Helm Chart here: <a
                href="https://github.com/kellnr/helm">Kellnr
                Helm Chart</a>
            </TextBlock>

            <SubHeader id="pre-built-binaries">Pre-built Binaries</SubHeader>
            <TextBlock>
              Pre-built binaries for Linux, Windows, and macOS are published as release assets on
              GitHub. The links below always point to the latest release. Download the archive for
              your platform, extract it, and run Kellnr directly. You can also browse all versions on
              the <a href="https://github.com/kellnr/kellnr/releases">GitHub Releases</a> page.
            </TextBlock>
            <TableBlock>
              <thead>
                <tr>
                  <th scope="col">Platform</th>
                  <th scope="col">Architecture</th>
                  <th scope="col">Download</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td>Linux (glibc 2.36+)</td>
                  <td>x86_64</td>
                  <td><a href="https://github.com/kellnr/kellnr/releases/latest/download/kellnr-x86_64-unknown-linux-gnu.zip">kellnr-x86_64-unknown-linux-gnu.zip</a></td>
                </tr>
                <tr>
                  <td>Linux (glibc 2.36+)</td>
                  <td>ARM64</td>
                  <td><a href="https://github.com/kellnr/kellnr/releases/latest/download/kellnr-aarch64-unknown-linux-gnu.zip">kellnr-aarch64-unknown-linux-gnu.zip</a></td>
                </tr>
                <tr>
                  <td>Linux (musl, static)</td>
                  <td>x86_64</td>
                  <td><a href="https://github.com/kellnr/kellnr/releases/latest/download/kellnr-x86_64-unknown-linux-musl.zip">kellnr-x86_64-unknown-linux-musl.zip</a></td>
                </tr>
                <tr>
                  <td>Linux (musl, static)</td>
                  <td>ARM64</td>
                  <td><a href="https://github.com/kellnr/kellnr/releases/latest/download/kellnr-aarch64-unknown-linux-musl.zip">kellnr-aarch64-unknown-linux-musl.zip</a></td>
                </tr>
                <tr>
                  <td>Windows</td>
                  <td>x86_64</td>
                  <td><a href="https://github.com/kellnr/kellnr/releases/latest/download/kellnr-x86_64-windows.zip">kellnr-x86_64-windows.zip</a></td>
                </tr>
                <tr>
                  <td>Windows</td>
                  <td>ARM64</td>
                  <td><a href="https://github.com/kellnr/kellnr/releases/latest/download/kellnr-aarch64-windows.zip">kellnr-aarch64-windows.zip</a></td>
                </tr>
                <tr>
                  <td>macOS (Apple Silicon)</td>
                  <td>ARM64</td>
                  <td><a href="https://github.com/kellnr/kellnr/releases/latest/download/kellnr-aarch64-apple-darwin.zip">kellnr-aarch64-apple-darwin.zip</a></td>
                </tr>
              </tbody>
            </TableBlock>

            <MinorHeader id="linux" icon="linux">Linux</MinorHeader>
            <TextBlock>
              Required dependencies: <code>curl</code> and <code>unzip</code>. Set <code>$ARCH</code>
              to the target that matches your system:
              <ul>
                <li><code>x86_64-unknown-linux-gnu</code> / <code>aarch64-unknown-linux-gnu</code> (glibc 2.36 or
                  newer, for example Debian 12, Ubuntu 24.04 or RHEL 10)</li>
                <li><code>x86_64-unknown-linux-musl</code> / <code>aarch64-unknown-linux-musl</code> (static,
                  distribution-independent; use it on systems with an older glibc, such as Ubuntu 22.04 or RHEL 8 and 9)</li>
              </ul>
            </TextBlock>
            <CodeBlock lang="bash">
              # Download the latest release (set $ARCH to your target, see above)
              curl -L -o kellnr-latest.zip \
                "https://github.com/kellnr/kellnr/releases/latest/download/kellnr-$ARCH.zip"

              # Unzip
              unzip -o kellnr-latest.zip -d ./kellnr
              cd ./kellnr

              # (Optional) Create a configuration file
              ./kellnr config init -o kellnr.toml
              # Edit kellnr.toml to set admin_pwd, origin hostname, etc.

              # Open the configured port (default 8000), then start Kellnr
              ./kellnr start -d /path/to/data/dir

              # Or start with a configuration file
              ./kellnr -c kellnr.toml start
            </CodeBlock>

            <MinorHeader id="windows" icon="microsoft-windows">Windows</MinorHeader>
            <TextBlock>
              Download the archive for your architecture, extract it, and run Kellnr directly.
              <ul>
                <li><a href="https://github.com/kellnr/kellnr/releases/latest/download/kellnr-x86_64-windows.zip">kellnr-x86_64-windows.zip</a> (x86_64)</li>
                <li><a href="https://github.com/kellnr/kellnr/releases/latest/download/kellnr-aarch64-windows.zip">kellnr-aarch64-windows.zip</a> (ARM64)</li>
              </ul>
            </TextBlock>
            <CodeBlock lang="powershell">
              # Download and extract (PowerShell)
              Invoke-WebRequest -Uri "https://github.com/kellnr/kellnr/releases/latest/download/kellnr-x86_64-windows.zip" -OutFile kellnr.zip
              Expand-Archive kellnr.zip -DestinationPath kellnr
              cd kellnr

              # (Optional) Create a configuration file
              .\kellnr.exe config init -o kellnr.toml

              # Start Kellnr
              .\kellnr.exe start -d C:\path\to\data\dir
            </CodeBlock>
            <CalloutBlock variant="warn">
              The Windows binaries are not tested and are provided on a best-effort basis. If you encounter
              any issues, please report them on <a href="https://github.com/kellnr/kellnr/issues">GitHub</a>.
            </CalloutBlock>

            <MinorHeader id="macos" icon="apple">macOS</MinorHeader>
            <TextBlock>
              Pre-built macOS binaries for Apple Silicon are published as release assets on GitHub. The
              binary is signed with an Apple Developer ID and notarized by Apple, so it runs without any
              Gatekeeper warnings after downloading.
              <ul>
                <li><a href="https://github.com/kellnr/kellnr/releases/latest/download/kellnr-aarch64-apple-darwin.zip">kellnr-aarch64-apple-darwin.zip</a> (Apple Silicon / ARM64)</li>
              </ul>
            </TextBlock>
            <CodeBlock lang="bash">
              # Download and extract
              curl -L -o kellnr-latest.zip \
                "https://github.com/kellnr/kellnr/releases/latest/download/kellnr-aarch64-apple-darwin.zip"
              unzip -o kellnr-latest.zip -d ./kellnr
              cd ./kellnr

              # (Optional) Create a configuration file
              ./kellnr config init -o kellnr.toml

              # Start Kellnr with the data directory
              ./kellnr start -d /path/to/data/dir
            </CodeBlock>

            <SubHeader id="install-script">Install Script</SubHeader>
            <TextBlock>
              The installation script is tested on current Debian Server versions. Any other modern Linux
              distribution may work, but we cannot guarantee that. If the script does not work for your distribution,
              try the <i>-m</i> flag. This forces the installer script to use a static binary compiled with <i>musl</i>,
              which works independent of any distribution. Without <i>-m</i>, the script installs the glibc binary,
              which needs glibc 2.36 or newer (Debian 12 and later). If that does not work, have a look at the
              <router-link to="#pre-built-binaries">Pre-built Binaries</router-link> section.
              The script will automatically install the right
              version for your architecture. Currently supported are x64 and aarch64 (arm64). <br />
              <br />
              Before starting the installation process, make sure you have the needed rights (sudo) and
              checked the list with possible options below.
              Remember that if you used rustup to install cargo there might be a high chance that rustc is only
              installed for your own user and not root.
            </TextBlock>

            <CodeBlock lang="bash">
              # Go to the directory where Kellnr should be installed. For example:
              cd ~

              # Example: Download and install Kellnr as a systemd service with a custom
              # admin password for Kellnr
              curl -s https://raw.githubusercontent.com/kellnr/installer/main/install.sh \
              | sudo bash -s -- -s -p myadminpwd
              # Alternatively, if you installed cargo using rustup:
              curl -s https://raw.githubusercontent.com/kellnr/installer/main/install.sh \
              | sudo PATH="$HOME/.cargo/bin:$PATH" bash -s -- -s -p myadminpwd

              # Start the service (if installed with -s flag)
              sudo systemctl enable kellnr
              sudo systemctl start kellnr

              # Check if the service runs
              sudo systemctl status kellnr

              # Open the configured port (default 8000)
            </CodeBlock>

            <TableBlock>
              <thead>
                <tr>
                  <th scope="col">Argument</th>
                  <th scope="col">Description</th>
                  <th scope="col">Remark</th>
                  <th scope="col">Required</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td>-d /data/dir</td>
                  <td>Directory where Kellnr saves all data, e.g. uploaded crates</td>
                  <td>Must be different to the installation directory. Default is <i>$HOME/kdata</i></td>
                  <td>No</td>
                </tr>
                <tr>
                  <td>-h</td>
                  <td>Show help</td>
                  <td>-</td>
                  <td>No</td>
                </tr>
                <tr>
                  <td>-v "1.0.0"</td>
                  <td>Install a specific version</td>
                  <td>Default is the latest version</td>
                  <td>No</td>
                </tr>
                <tr>
                  <td>-p password</td>
                  <td>Password for the admin user</td>
                  <td>Default is random (printed on installation)</td>
                  <td>No</td>
                </tr>
                <tr>
                  <td>-t access_token</td>
                  <td>Cargo access token for the admin user</td>
                  <td>Default is random (printed on installation)</td>
                  <td>No</td>
                </tr>
                <tr>
                  <td>-s</td>
                  <td>Create systemd service for Kellnr</td>
                  <td>Needs "sudo" rights</td>
                  <td>No</td>
                </tr>
                <tr>
                  <td>-m</td>
                  <td>Install a static binary compiled with musl</td>
                  <td>Defaults to "false"</td>
                  <td>No</td>
                </tr>
              </tbody>
            </TableBlock>

            <SubHeader id="package-managers">Package Managers</SubHeader>
            <TextBlock>
              Kellnr can be found in the Arch User Repo (aur): <a
                href="https://aur.archlinux.org/packages/kellnr">Kellnr - AUR</a>
              If you use the <a href="https://github.com/Jguer/yay">yay</a> package manager you can install Kellnr with
              the following command.
            </TextBlock>
            <CodeBlock lang="bash">
              # Install Kellnr with yay
              yay -S kellnr
            </CodeBlock>

            <TextBlock>
              <b>Nix Flake</b><br />
              Kellnr provides a Nix flake that can be used to run Kellnr directly or install it into your
              system profile. The flake supports <code>x86_64-linux</code>, <code>aarch64-linux</code>,
              <code>x86_64-darwin</code>, and <code>aarch64-darwin</code>.
            </TextBlock>
            <CodeBlock lang="bash">
              # Run Kellnr directly without installing
              nix run github:kellnr/kellnr -- start -d /path/to/data/dir

              # Install Kellnr into your profile
              nix profile install github:kellnr/kellnr

              # Start Kellnr after installing
              kellnr start -d /path/to/data/dir
            </CodeBlock>
            <TextBlock>
              To use Kellnr as an input in your own flake (e.g. for a NixOS module or development shell):
            </TextBlock>
            <CodeBlock lang="nix">
              {
                inputs = {
                  nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
                  kellnr.url = "github:kellnr/kellnr";
                };

                outputs = { nixpkgs, kellnr, ... }: {
                  # Use kellnr.packages.${system}.default
                };
              }
            </CodeBlock>

            <SubHeader id="build-from-source">Build from Source</SubHeader>
            <TextBlock>
              If you have Rust and Cargo installed on your system, you can install Kellnr with Cargo.
              This builds Kellnr from source on your machine.
            </TextBlock>
            <CodeBlock lang="bash">
              # Install Kellnr with Cargo
              cargo install kellnr
              # If you run into issues with OpenSSL, try the following command:
              cargo install kellnr --features vendored-openssl
              # Start kellnr (if not in PATH, the binary is located in $HOME/.cargo/bin/)
              kellnr start -d /path/to/data/dir
            </CodeBlock>

            <SubHeader id="verify-releases">Verify Releases</SubHeader>
            <TextBlock>
              Starting with Kellnr 7.2.0, the release workflow signs the Docker images and the release archives of all
              platforms with <a href="https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations">GitHub
                artifact attestations</a>. The attestations prove that an image or binary was built by the release
              workflow of <i>kellnr/kellnr</i> from the tagged commit
              (<a href="https://slsa.dev/spec/v1.0/provenance">SLSA build provenance</a>). Verify them with the
              <a href="https://cli.github.com/">GitHub CLI</a>.
            </TextBlock>

            <MinorHeader id="verify-docker">Docker Images</MinorHeader>
            <TextBlock>
              Both images, <i>kellnr</i> and <i>kellnr-minimal</i>, carry a signed build provenance and a signed
              CycloneDX SBOM of the Kellnr binary in the image. The SBOM lists the crates and npm packages compiled
              into Kellnr.
            </TextBlock>
            <CodeBlock lang="bash">
              # Verify that the image was built by the Kellnr release workflow
              gh attestation verify oci://ghcr.io/kellnr/kellnr:7.2.0 --repo kellnr/kellnr

              # Verify the SBOM attestation and save the SBOM
              gh attestation verify oci://ghcr.io/kellnr/kellnr:7.2.0 --repo kellnr/kellnr \
                --predicate-type https://cyclonedx.org/bom \
                --format json --jq '.[0].verificationResult.statement.predicate' > kellnr-image.cdx.json
            </CodeBlock>
            <TextBlock>
              In addition, each image contains the unsigned attestations of Docker BuildKit: an SPDX SBOM of the
              image and a build provenance that lists the base images and the release archive of Kellnr with their
              digests. Up to Kellnr 7.4, the BuildKit SBOM lists only the operating system packages; starting with
              Kellnr 7.5.0, it also lists the crates and npm packages of Kellnr.
            </TextBlock>
            <CodeBlock lang="bash"><span v-pre>
              # SBOM of the image
              docker buildx imagetools inspect ghcr.io/kellnr/kellnr:7.2.0 --format '{{ json .SBOM }}'

              # BuildKit build provenance
              docker buildx imagetools inspect ghcr.io/kellnr/kellnr:7.2.0 --format '{{ json .Provenance }}'
            </span></CodeBlock>

            <MinorHeader id="verify-binaries">Binaries and SBOMs</MinorHeader>
            <TextBlock>
              The release archives for Linux, Windows and macOS are attested as well, each with a build provenance
              and its SBOM. Each release contains these CycloneDX SBOMs:
              <ul>
                <li><code>kellnr-&lt;target&gt;.cdx.json</code>, one next to each archive, for example
                  <code>kellnr-x86_64-unknown-linux-gnu.cdx.json</code>: the crates and npm packages compiled into
                  the binary of the archive. The Docker images carry the SBOM of the x86_64 archive they contain.
                  Releases up to 7.4 have one SBOM per platform instead,
                  <code>kellnr-binary-&lt;platform&gt;-&lt;version&gt;.cdx.json</code>.</li>
                <li><code>kellnr-&lt;version&gt;.cdx.json</code>: everything in the repository, including test and
                  development dependencies.</li>
              </ul>
            </TextBlock>
            <CodeBlock lang="bash">
              # Verify a downloaded archive, the command is the same for every platform
              gh attestation verify kellnr-x86_64-unknown-linux-gnu.zip --repo kellnr/kellnr
              gh attestation verify kellnr-x86_64-windows.zip --repo kellnr/kellnr
              gh attestation verify kellnr-aarch64-apple-darwin.zip --repo kellnr/kellnr

              # Verify the SBOM attestation of an archive and save the SBOM
              gh attestation verify kellnr-x86_64-windows.zip --repo kellnr/kellnr \
                --predicate-type https://cyclonedx.org/bom \
                --format json --jq '.[0].verificationResult.statement.predicate' > kellnr-x86_64-windows.cdx.json
            </CodeBlock>

            <MinorHeader id="vulnerability-scanners">Vulnerability Scanners</MinorHeader>
            <TextBlock>
              Starting with Kellnr 7.5.0, all binaries are built with
              <a href="https://github.com/rust-secure-code/cargo-auditable">cargo auditable</a>, which embeds the
              list of crates in the binary. Scanners such as Trivy, Grype, Syft and Docker Scout find the crates in
              the binaries and in the Docker images without any extra file. The npm packages of the web UI are listed
              in <code>sbom/kellnr-ui.cdx.json</code> in each archive and in
              <code>/usr/share/kellnr/sbom/kellnr-ui.cdx.json</code> in the images. Trivy reads this file in image
              and root file system scans and Syft with <code>--select-catalogers +sbom-cataloger</code>. Grype scans
              it as an SBOM.
            </TextBlock>
            <CodeBlock lang="bash">
              # Scan an image
              trivy image ghcr.io/kellnr/kellnr:7.5.0
              grype ghcr.io/kellnr/kellnr:7.5.0

              # Scan an unpacked archive
              trivy rootfs ./kellnr
              grype dir:./kellnr
              grype sbom:./kellnr/sbom/kellnr-ui.cdx.json
            </CodeBlock>

            <MainHeader id="uninstall" icon="delete">Uninstall</MainHeader>
            <TextBlock>
              How you remove Kellnr depends on how you installed it. In every case, Kellnr keeps all its
              data (crates, users, settings) in the data directory you passed with <code>-d</code> (or
              the mounted Docker volume). Deleting that directory removes all data permanently, so back
              it up first if you might need it again.
            </TextBlock>
            <TableBlock>
              <thead>
                <tr>
                  <th scope="col">Installed via</th>
                  <th scope="col">How to remove</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td><router-link to="#docker-container">Docker</router-link></td>
                  <td><code>docker rm -f kellnr</code>, then delete the mounted data directory.</td>
                </tr>
                <tr>
                  <td><router-link to="#pre-built-binaries">Pre-built binary</router-link> (Linux/Windows/macOS)</td>
                  <td>Delete the extracted Kellnr directory and the data directory.</td>
                </tr>
                <tr>
                  <td><router-link to="#install-script">Install Script</router-link> (systemd)</td>
                  <td>Run the uninstaller from besides the installation directory:<br /><code style="overflow-wrap: anywhere;">curl -s https://raw.githubusercontent.com/kellnr/installer/main/uninstall.sh | sudo bash</code></td>
                </tr>
                <tr>
                  <td><router-link to="#package-managers">Package Managers</router-link></td>
                  <td><code>yay -Rns kellnr</code> (AUR) or <code>nix profile remove kellnr</code> (Nix).</td>
                </tr>
                <tr>
                  <td><router-link to="#build-from-source">Cargo</router-link></td>
                  <td><code>cargo uninstall kellnr</code>, then delete the data directory.</td>
                </tr>
                <tr>
                  <td><router-link to="#helm-chart">Kubernetes (Helm)</router-link></td>
                  <td><code>helm uninstall kellnr</code>. Deletes all data if the <i>PersistentVolume</i> was created by the chart.</td>
                </tr>
              </tbody>
            </TableBlock>

            <MainHeader id="configuration" icon="cog">Configuration</MainHeader>
            <TextBlock>
              Kellnr expects all configuration settings to be set on application startup. If you need to
              change the configuration, update the config file, set environment variables, or pass CLI
              arguments, then restart Kellnr. Configuration sources are applied in the following priority
              (highest to lowest):
              <ol>
                <li>CLI arguments (e.g., <code>--local-port 8080</code>)</li>
                <li>Environment variables (e.g., <code>KELLNR_LOCAL__PORT=8080</code>)</li>
                <li>Configuration file</li>
                <li>Default values</li>
              </ol>
              For CLI argument details, see the <router-link to="#cli">Command Line Interface</router-link> section.
            </TextBlock>

            <SubHeader id="config-file">Config File</SubHeader>
            <TextBlock>
              Kellnr can use a TOML configuration file. You can generate a default configuration file using
              <code>kellnr config init</code> or specify a custom config file path with the <code>-c</code>
              flag (e.g., <code>kellnr -c /etc/kellnr.toml start</code>). Values from the config file can be
              overwritten by environment variables or CLI arguments. See below for possible values.
            </TextBlock>

            <SubHeader id="env-variables">Environment Variables</SubHeader>
            <TextBlock>
              All values from the config file can be overwritten by environment variables. This is the
              recommended way for Kubernetes and Docker installations. Environment variables follow the
              pattern <code>KELLNR_SECTION__KEY</code> (note the double underscore). See below for possible values.
            </TextBlock>

            <SubHeader id="config-values">Config Values</SubHeader>
            <TextBlock>
              Beware that the default values and required values differ for the Helm chart. See
              <router-link to="#helm-chart">Helm Chart
              </router-link>
              for more information. Some values are only used on
              first start and than written to the internal database of Kellnr. These values cannot be
              overwritten after the first start of Kellnr, except through the UI of Kellnr.
            </TextBlock>

            <nav class="config-jump" aria-label="Jump to configuration group">
              <span class="config-jump-label">Jump to:</span>
              <router-link v-for="group in configGroups" :key="group.id" :to="`#${group.id}`">{{ group.navLabel ?? group.title }}</router-link>
            </nav>

            <template v-for="group in configGroups" :key="group.id">
              <MinorHeader :id="group.id">{{ group.title }}</MinorHeader>
              <TextBlock v-if="group.id === 'config-gcs'">
                Google Cloud Storage is an alternative to <router-link to="#config-s3">S3</router-link>. Only one
                remote storage backend can be enabled at a time; Kellnr exits on startup if both
                <code>s3.enabled</code> and <code>gcs.enabled</code> are set. Credentials are taken from
                Application Default Credentials, so Kellnr picks up
                <code>GOOGLE_APPLICATION_CREDENTIALS</code>, the <code>gcloud</code> ADC file, workload identity,
                or the metadata server without any credential settings of its own.
              </TextBlock>
              <ConfigGrid>
                <ConfigCard v-for="entry in group.entries" :key="entry.toml" v-bind="entry" />
              </ConfigGrid>
            </template>

            <SubHeader id="authentication">Authentication</SubHeader>
            <TextBlock>
              Authentication is required by cargo and Kellnr to push crates. See
              <router-link to="#configure-cargo">Configure Cargo
              </router-link>
              for more information. Authentication on
              pull can be enabled by setting <code>registry.auth_required = true</code> in the config file,
              the environment variable <code>KELLNR_REGISTRY__AUTH_REQUIRED=true</code>, or the CLI flag
              <code>--registry-auth-required</code>. This will force cargo to authenticate on pull as well
              and forces users of the web UI to log in to see any details of crates.
              <br />
              <br />
              If <code>auth_required</code> is set to <code>true</code>, Kellnr needs to be able to authenticate against
              itself. If the doc generation is enabled, the docs can only be build successfully, if Kellnr can pull the
              dependencies from itself.
              To allow that, you have to provide Kellnr with a valid registry authentication token for itself. See <a
                href="https://doc.rust-lang.org/cargo/reference/config.html#hierarchical-structure">Cargo Config</a>,
              where Kellnr searches for a config.
              <br />
              <br />
              It is also possible to restrict crate pulls on a per-crate basis using crate access restriction (available
              in the web UI in the settings tab of a crate). A restricted crate can only be downloaded by
              administrators, crate owners, crate users and members of crate groups. Only administrators can turn the
              restriction on or off. Administrators and crate owners can manage the crate users and crate groups,
              both in the web UI and through the API: <code>GET /api/v1/crates/{crate}/crate_users</code> lists the
              crate users, <code>PUT</code> and <code>DELETE /api/v1/crates/{crate}/crate_users/{name}</code> add and
              remove one, and <code>crate_groups</code> works the same for crate groups. Read-only owners can only
              list them.
              <br />
              <br />
              For everyone else a restricted crate does not exist: it is left out of crate lists, search and
              statistics, and its crate page, readme, versions, owners, sparse index entry and hosted
              <router-link to="#rustdoc">rustdocs</router-link> answer with "not found". As cargo only sends
              credentials on index requests when <code>auth_required</code> is enabled, restricted crates need
              <code>auth_required = true</code> to be usable with cargo. When only specific crate users are allowed to
              download crates, cargo shall be authenticated on pull using the credentials of a user added to the crate
              users list.
              <br />
              <br />
              In the case of the Kellnr Docker image, you can mount a volume that contains the config file with the
              authentication token to <i>/home/kellnr/.cargo/config.toml</i> (the <code>CARGO_HOME</code> of the
              <i>kellnr</i> user).
              <br />
              <br />
              E.g. <i>docker run -v /path/to/config.toml:/home/kellnr/.cargo/config.toml:ro {{ KELLNR_IMAGE }}</i>
              <br />
              <br />
              For more information about authentication and how to configure cargo to use it see: <a
                href="https://doc.rust-lang.org/nightly/cargo/reference/registry-authentication.html">Registry
                Authentication</a>
            </TextBlock>

            <TextBlock>
              <b>Passwords and Sessions</b>
              <ul>
                <li>
                  Passwords are hashed with argon2id. Passwords stored by older Kellnr versions are upgraded
                  automatically on the next successful login.
                </li>
                <li>
                  Repeated wrong passwords for the same username are throttled: after
                  <code>registry.auth_max_failed_attempts</code> attempts within
                  <code>registry.auth_failed_attempts_window_seconds</code>, further attempts for that username are
                  rejected with HTTP 429 until the window has passed. This applies to the web UI login and to cargo
                  basic auth. Cargo tokens are not affected. Set <code>registry.auth_max_failed_attempts = 0</code> to
                  turn it off.
                </li>
                <li>
                  Changing your password signs out all your other sessions. When an administrator resets a
                  user's password, all sessions of that user are ended. Cargo tokens stay valid in both cases, so
                  delete them separately if they may be compromised.
                </li>
                <li>
                  Session cookies get the <i>Secure</i> flag when <code>origin.protocol</code> is <i>https</i>. If a
                  TLS-terminating proxy is in front of Kellnr and <code>origin.protocol</code> is <i>http</i>, set
                  <code>origin.cookie_secure = true</code>.
                </li>
              </ul>
            </TextBlock>

            <SubHeader id="oauth2">OAuth2/OIDC</SubHeader>
            <TextBlock>
              Kellnr supports OAuth2/OpenID Connect (OIDC) authentication, allowing users to log in with their existing
              identity provider credentials (e.g., Authentik, Keycloak, Okta, Azure AD). When enabled, an SSO login
              button
              appears on the login page alongside the traditional username/password form.<br />
              <br />
              <b>Features</b>
              <ul>
                <li>PKCE (Proof Key for Code Exchange) for secure authorization code flow</li>
                <li>Login state bound to the browser that started the login, to prevent login CSRF</li>
                <li>Automatic user provisioning on first login</li>
                <li>Group-based admin and read-only role assignment</li>
                <li>Customizable login button text</li>
                <li>Optional SSO-only mode that disables password login entirely</li>
                <li>RP-initiated logout, ending the session at the identity provider as well</li>
              </ul>
            </TextBlock>

            <TextBlock>
              <b>Configuration Example</b><br />
              To enable OAuth2, configure the following settings in your <i>default.toml</i> or via environment
              variables:
            </TextBlock>

            <CodeBlock lang="toml">
              [oauth2]
              enabled = true
              issuer_url = "https://authentik.example.com/application/o/kellnr/"
              client_id = "your-client-id"
              # client_secret should be set via KELLNR_OAUTH2__CLIENT_SECRET env var
              scopes = ["openid", "profile", "email"]
              auto_provision_users = true
              admin_group_claim = "groups"
              admin_group_value = "kellnr-admins"
              button_text = "Login with SSO"
            </CodeBlock>

            <TextBlock>
              <b>Identity Provider Setup</b><br />
              When configuring your identity provider (e.g., Authentik), you need to:
              <ol>
                <li>Create a new OAuth2/OIDC application</li>
                <li>Set the redirect URI to: <i>https://your-kellnr-host/api/v1/oauth2/callback</i></li>
                <li>Enable the required scopes: <i>openid</i>, <i>profile</i>, <i>email</i></li>
                <li>Note the client ID and client secret</li>
                <li>Find the issuer URL (typically the provider's base URL + application path)</li>
              </ol>
            </TextBlock>

            <TextBlock>
              <b>Multiple Audiences</b><br />
              Some identity providers, Zitadel among them, issue ID tokens whose <i>aud</i> claim lists several
              audiences instead of the client ID alone. Kellnr rejects an audience it does not know, because every
              audience named in a token is able to present that token to Kellnr. If your provider adds further
              audiences, list the ones you trust:
            </TextBlock>

            <CodeBlock lang="toml">
              [oauth2]
              additional_audiences = ["other-client-id", "project-id"]
            </CodeBlock>

            <TextBlock>
              The configured <i>client_id</i> still has to appear in the <i>aud</i> claim. The allowlist covers only
              the additional entries, and leaving it empty, the default, keeps every additional audience rejected.
              As an environment variable the list is comma-separated:
              <i>KELLNR_OAUTH2__ADDITIONAL_AUDIENCES=other-client-id,project-id</i>.
            </TextBlock>

            <TextBlock>
              <b>User Provisioning</b><br />
              When <i>auto_provision_users</i> is enabled (default), Kellnr automatically creates a local user account
              when someone logs in via OAuth2 for the first time. The username is determined in the following order:
              <ol>
                <li><i>preferred_username</i> claim from the ID token</li>
                <li>Local part of the <i>email</i> claim (before the @)</li>
                <li>The <i>sub</i> (subject) claim as a last resort</li>
              </ol>
              If the username already exists, a numeric suffix is appended (e.g., <i>john_2</i>).<br />
              <br />
              OAuth2 users can generate Cargo API tokens just like regular users, allowing them to publish and pull
              crates.
            </TextBlock>

            <TextBlock>
              <b>Read-Only Provisioning</b><br />
              To let everyone sign in and download crates, but only selected users publish, create provisioned users
              as read-only:
            </TextBlock>

            <CodeBlock lang="toml">
              [oauth2]
              auto_provision_users = true
              auto_provision_read_only = true
            </CodeBlock>

            <TextBlock>
              A user that the admin group claim makes admin is still created with full access. An admin grants write
              access to other users with <i>Unlock</i> in the user management. The setting only applies when a user is created,
              so later logins keep the access an admin granted.<br />
              <br />
              This suits identity providers without group claims, such as Google. If <i>read_only_group_claim</i>
              and <i>read_only_group_value</i> are configured, the identity provider decides on every login and the
              setting is ignored. Kellnr logs a warning at startup in that case, and when the setting is enabled
              without <i>auto_provision_users</i>.
            </TextBlock>

            <TextBlock>
              <b>Group-Based Roles</b><br />
              You can automatically assign admin or read-only roles based on group memberships from your identity
              provider.
              Configure the claim name (e.g., <i>groups</i>) and the group value that should grant the role:
            </TextBlock>

            <CodeBlock lang="toml">
              [oauth2]
              # Users in "kellnr-admins" group become admins
              admin_group_claim = "groups"
              admin_group_value = "kellnr-admins"

              # Users in "kellnr-readonly" group get read-only access
              read_only_group_claim = "groups"
              read_only_group_value = "kellnr-readonly"
            </CodeBlock>

            <TextBlock>
              A role is only granted if the configured claim itself contains the configured value. The claim can be
              a string, a list of strings or a boolean (granted for the value <i>true</i>). Kellnr does not fall back
              to other claims like <i>groups</i>, <i>roles</i> or <i>group</i>, so the claim name has to match the
              claim your identity provider actually sends, e.g. <i>cognito:groups</i> for AWS Cognito.
            </TextBlock>

            <TextBlock>
              <b>SSO-Only Login</b><br />
              By default, the SSO button sits next to the username and password form, so both login methods stay
              available. Set <i>enforced</i> to make SSO the only way in:
            </TextBlock>

            <CodeBlock lang="toml">
              [oauth2]
              enabled = true
              enforced = true
            </CodeBlock>

            <TextBlock>
              With enforcement on, Kellnr rejects every path that relies on a local password:
              <ul>
                <li>The login endpoint refuses username and password credentials</li>
                <li>Changing your own password and resetting another user's password are refused</li>
                <li>Creating a local user is refused, since users come from the identity provider</li>
                <li>HTTP Basic authentication against the registry API is refused</li>
              </ul>
              The web UI hides the matching forms and buttons, so the password form, the Change Password tab, the
              Add User form and the password reset action disappear.<br />
              <br />
              Cargo API tokens are unaffected. They are independent of how a user logs in, so
              <code>cargo publish</code> and <code>cargo add</code> keep working exactly as before.
            </TextBlock>

            <CalloutBlock variant="warn">
              Configure <i>admin_group_claim</i> and <i>admin_group_value</i> before enabling <i>enforced</i> on a
              fresh instance. The local admin account can no longer log in, and without a group mapping no user
              provisioned through SSO is ever promoted, which leaves the instance without an administrator. Kellnr
              logs a warning at startup when it detects this combination.
            </CalloutBlock>

            <TextBlock>
              Kellnr also refuses to start when <i>enforced</i> is set but the OIDC handler cannot be initialized,
              for example because the provider is unreachable or the issuer URL is malformed. Starting anyway would
              serve a registry that nobody can log into, so the process exits with status code 1 and logs the reason
              instead.
            </TextBlock>

            <TextBlock>
              <b>Skipping the Login Page</b><br />
              Once SSO is the only login method, the login page holds a single button. Set <i>auto_redirect</i> to
              send users straight to the identity provider instead:
            </TextBlock>

            <CodeBlock lang="toml">
              [oauth2]
              enabled = true
              enforced = true
              auto_redirect = true
            </CodeBlock>

            <TextBlock>
              <i>auto_redirect</i> requires <i>enforced</i>, and <i>enforced</i> requires <i>enabled</i>. Kellnr
              rejects a configuration that sets one without the other, rather than silently disabling all login.
            </TextBlock>

            <TextBlock>
              <b>Logout</b><br />
              When your provider advertises an <i>end_session_endpoint</i> in its discovery document (RP-Initiated
              Logout 1.0), logging out of Kellnr also ends the session at the provider. Kellnr redirects the browser
              to that endpoint with the ID token as <i>id_token_hint</i>, and the provider redirects back to Kellnr
              afterwards. Add your Kellnr URL to the provider's list of allowed post-logout redirect URIs, otherwise
              the provider refuses the redirect:
              <ul>
                <li><i>https://your-kellnr-host/</i></li>
                <li><i>https://your-kellnr-host/your-prefix/</i> when <i>origin.path</i> is set</li>
              </ul>
              Providers without an <i>end_session_endpoint</i> only have the local Kellnr session cleared, so the
              provider may sign the user straight back in on the next login attempt.
            </TextBlock>

            <TextBlock>
              Kellnr keeps the ID token in a cookie to pass it back as <i>id_token_hint</i>. Browsers cap a single
              cookie at roughly 4 KB, so a very large ID token, typically one carrying many group memberships, is
              dropped and the provider session is no longer ended on logout. The local Kellnr session is still
              cleared, so the only visible symptom is that the provider signs the user straight back in. If you hit
              this, trim the claims your provider puts in the ID token.
            </TextBlock>

            <CalloutBlock variant="warn">
              The client secret should be kept confidential. It is recommended to set it via the
              <i>KELLNR_OAUTH2__CLIENT_SECRET</i> environment variable rather than storing it in the config file.
            </CalloutBlock>

            <SubHeader id="cratesio-proxy">Crates.io Proxy Cache</SubHeader>
            <TextBlock>
              Kellnr can be used as a proxy cache for <a href="https://crates.io/">crates.io</a>. If the
              proxy is enabled, Kellnr caches all crates requested from <a href="https://crates.io/">crates.io</a>
              after their first download. All subsequent request for that crate are then served by Kellnr
              instead of <a href="https://crates.io/">crates.io</a>. To enable the proxy, set
              <code>proxy.enabled = true</code> in the config file, the environment variable
              <code>KELLNR_PROXY__ENABLED=true</code>, or use the CLI flag <code>--proxy-enabled</code>.<br />
              <br />
              <b>Attention</b><br />
              If you enable the proxy, Kellnr caches every crate from crates.io that is requested through Kellnr. This
              means that the first download of a crate is a bit slower, as it is first downloaded from crates.io and
              then cached by Kellnr. All subsequent request are faster, as Kellnr now responds from the cache and
              crates.io is not requested anymore.
              <br />
              We strongly recommend to run Kellnr on fast SSD storage if you enable the crates.io proxy.
              The index is very IO heavy and the speed of the disk determines how fast cargo is able to
              resolve and update the index if you create a new Rust project.<br />
              <br />
              As the proxy caches all crates that are requested, it can grow significantly in size. The
              index alone takes several GB. We recommend 50GB-100GB for the cached crates.<br />
              <br />
              <b>Deleted crates</b><br />
              crates.io deletes crates and versions, e.g. malicious ones. By default, Kellnr keeps serving them from
              its cache. With <code>proxy.remove_deleted_versions = true</code>, the environment variable
              <code>KELLNR_PROXY__REMOVE_DELETED_VERSIONS=true</code>, or the CLI flag
              <code>--proxy-remove-deleted-versions</code>, Kellnr removes a deleted version from its index and deletes
              its cached crate file the next time it refreshes the index of the crate. A crate that crates.io no longer
              knows is removed completely. Builds that depend on a removed version fail, like they would with
              crates.io. If <code>proxy.index</code> points to a mirror, Kellnr follows what the mirror serves.<br />
              <br />
              For information on how to configure cargo to Kellnr instead of crates.io, see
              <router-link to="#configure-cargo">Configure Cargo
              </router-link>.
            </TextBlock>

            <SubHeader id="license-filter">License Filter</SubHeader>
            <TextBlock>
              Kellnr can deny the download of crates whose license is not allowed. The filter is configured
              separately for crates from the crates.io proxy, in the <code>cratesio_filter</code> section, and for
              crates hosted in Kellnr, in the <code>registry_filter</code> section. Both have the same settings and
              are disabled by default. Publishing is never blocked, only downloads.
            </TextBlock>

            <CodeBlock lang="toml">
              [cratesio_filter]
              license_enabled = true
              license_allowed = ["MIT", "Apache-2.0", "BSD-3-Clause", "Unicode-3.0"]
              license_unknown = "deny"
              license_exempt_crates = ["ring"]

              [registry_filter]
              license_enabled = true
              license_allowed = ["MIT", "Apache-2.0"]
            </CodeBlock>

            <TextBlock>
              The license of a crate is an <a href="https://spdx.org/licenses/">SPDX</a> expression. With
              <code>OR</code>, one allowed license is enough, e.g. <code>MIT OR Apache-2.0</code> is allowed if
              <code>MIT</code> is. With <code>AND</code>, every license must be allowed. A license with an exception,
              e.g. <code>Apache-2.0 WITH LLVM-exception</code>, is allowed if its license is. To allow it only with
              that exception, list the full expression instead. Older notations like <code>MIT/Apache-2.0</code> are
              accepted.<br />
              <br />
              The license is unknown if a crate declares none (e.g. only a license file), if its license is not a
              valid SPDX expression, or if Kellnr could not fetch it from crates.io.
              <code>license_unknown</code> decides for all of these cases. Crates listed in
              <code>license_exempt_crates</code> are always allowed.<br />
              <br />
              A denied download is answered with status 403 and a plain text message that names the crate, the
              version and the reason, which cargo shows to the user. The filter also applies to crates that are already cached, so a
              changed policy takes effect immediately.<br />
              <br />
              <b>Attention</b><br />
              The filter only takes effect if cargo downloads crates through Kellnr. The index is served unfiltered,
              so cargo resolves blocked versions and the build fails when it downloads them.
            </TextBlock>

            <SubHeader id="min-release-age">Minimum Release Age</SubHeader>
            <TextBlock>
              Kellnr can hold back new versions from the crates.io proxy until they are a minimum age. This gives the
              community and scanners time to find a malicious or compromised release before your builds use it. The
              age counts from the time crates.io published the version. Set it in seconds with
              <code>cratesio_filter.min_release_age_seconds</code>, the environment variable
              <code>KELLNR_CRATESIO_FILTER__MIN_RELEASE_AGE_SECONDS</code>, or the CLI flag
              <code>--cratesio-filter-min-release-age</code>. The default <code>0</code> turns it off.
            </TextBlock>

            <CodeBlock lang="toml">
              [cratesio_filter]
              # 3 days
              min_release_age_seconds = 259200
              min_release_age_exempt_crates = ["openssl"]

              [proxy]
              remove_deleted_versions = true
            </CodeBlock>

            <TextBlock>
              A version younger than the minimum age is left out of the index, so cargo resolves the newest version
              that is old enough. If no version of a crate is old enough, cargo reports that the crate doesn't exist.
              A held-back version can't be downloaded either, e.g. if a <code>Cargo.lock</code> pins it. Kellnr answers
              with status 403 and a message that tells when the version was published and how long it is held back,
              which cargo shows to the user. This also applies to crates that are already cached. Once a version is
              old enough, Kellnr serves it without any further action, and a changed minimum age takes effect
              immediately. With <code>proxy.download_on_update</code>, held-back versions aren't downloaded in
              advance.<br />
              <br />
              Versions of the crates in <code>min_release_age_exempt_crates</code> are served right away, e.g. to let
              an urgent security fix through. Names are compared like cargo does, so <code>tokio-util</code> also
              matches <code>tokio_util</code>. An invalid crate name stops Kellnr at startup.<br />
              <br />
              <b>Attention</b><br />
              crates.io deletes malicious versions, often while they would still be held back. Enable
              <router-link to="#cratesio-proxy">proxy.remove_deleted_versions</router-link> together with the minimum
              release age. Otherwise, Kellnr keeps a deleted version in its cache and serves it once it is old
              enough.<br />
              <br />
              The minimum release age only applies to the index and the downloads of the crates.io proxy. Crates
              hosted in Kellnr are not affected. The search and the web UI show all versions. The documentation
              builder resolves the dependencies of a crate directly from crates.io, so the minimum release age
              doesn't apply to it. Versions that Kellnr cached before crates.io recorded publish times have none and
              are always served.
            </TextBlock>

            <SubHeader id="database">Database Backend</SubHeader>
            <TextBlock>
              Kellnr uses <a href="https://sqlite.org/index.html">Sqlite</a> as its default database
              backend. This is the default way to run Kellnr. If you want to use <a
                href="https://www.postgresql.org/">PostgreSQL</a> instead,
              you can enable it by setting <code>postgresql.enabled = true</code> in the config file,
              the environment variable <code>KELLNR_POSTGRESQL__ENABLED=true</code>, or the CLI flag
              <code>--postgresql-enabled</code>.<br />
              <br />
              If you enable PostgreSQL, you need to set the following values in the config file,
              environment variables, or CLI arguments:
              <ul>
                <li><code>postgresql.address</code> / <code>KELLNR_POSTGRESQL__ADDRESS</code> /
                  <code>--postgresql-address</code>
                </li>
                <li><code>postgresql.port</code> / <code>KELLNR_POSTGRESQL__PORT</code> / <code>--postgresql-port</code>
                </li>
                <li><code>postgresql.db</code> / <code>KELLNR_POSTGRESQL__DB</code> / <code>--postgresql-db</code></li>
                <li><code>postgresql.user</code> / <code>KELLNR_POSTGRESQL__USER</code> / <code>--postgresql-user</code>
                </li>
                <li><code>postgresql.pwd</code> / <code>KELLNR_POSTGRESQL__PWD</code> / <code>--postgresql-pwd</code>
                </li>
              </ul>
              Alternatively, you can provide a raw connection string with
              <code>postgresql.connection_string</code> / <code>KELLNR_POSTGRESQL__CONNECTION_STRING</code> /
              <code>--postgresql-connection-string</code>. The string is passed directly to the database
              driver, which allows advanced connection parameters like TLS settings, e.g.
              <code>postgres://user:password@db.example.com:5432/kellnr?sslmode=verify-full</code>.
              If set, the individual values above are ignored. Special characters in the user name or
              password must be percent-encoded.<br />
              <br />
              The PostgreSQL database needs to be created manually before starting Kellnr. Kellnr will
              create all tables and indexes automatically on first start.
            </TextBlock>

            <SubHeader id="webhooks">Webhooks</SubHeader>
            <TextBlock>
              Kellnr offers a basic webhook functionality allowing callback notifications
              when crates are added or modified.<br /><br />
              Webhooks can be registered by admin users via API calls:
            </TextBlock>

            <CodeBlock lang="bash">
              curl kellnr_url/api/v1/webhooks -X POST \
              -H "Authorization: Bearer ADMIN-TOKEN" \
              -H "Content-Type: application/json" \
              -d '{
              "type": "crate_yank",
              "callback_url": "http://my-other-service:8000/crate-yank",
              "name": "My yank webhook",
              "secret": "whsec_YOUR-BASE64-SECRET"
              }'

              # Successful response will contain registered webhook's id:
              {"id":"f9e8a090-7144-48ff-89d6-fa774d24f59b"}

              # Sample payload sent after a yank event:
              {
              "data": { "crate_name": "test_crate", "original_name": "Test_Crate", "crate_version": "0.1.2" },
              "timestamp": "2025-09-24T15:19:04.842575427Z",
              "type": "crate_yank"
              }
            </CodeBlock>

            <TextBlock>
              Available event types are:
              <ul>
                <li><i>crate_add</i></li>
                <li><i>crate_update</i></li>
                <li><i>crate_yank</i>: a version was yanked, through cargo or the web UI</li>
                <li><i>crate_unyank</i>: a version was unyanked, through cargo or the web UI</li>
              </ul>
              The payload contains the lowercase crate name as <i>crate_name</i> and the name the crate was
              published with as <i>original_name</i>.<br /><br />

              Unsuccessful deliveries are retried in increasing time intervals, based on Github's guidelines:
              <a
                href="https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md#deliverability-and-reliability">
                https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md#deliverability-and-reliability
              </a>
              <br />
              Deliveries that fail the same way on every attempt, because of an invalid URL, a refused target or an
              invalid secret, are dropped right away and logged as an error.
              <br /><br />
              <b>Callback URLs</b>
              <ul>
                <li>The <i>callback_url</i> has to be an absolute <i>http</i> or <i>https</i> URL.</li>
                <li>Redirects are not followed. Register the final URL, e.g. the <i>https</i> URL directly instead
                  of an <i>http</i> URL that redirects to it.</li>
                <li>Deliveries to link-local and cloud metadata addresses (169.254.0.0/16, fe80::/10,
                  fd00:ec2::254, 100.100.100.200) are always refused. Internal hosts and private networks are allowed
                  by default, as they are common targets for a self-hosted registry. Set
                  <code>webhooks.block_private_targets = true</code> to refuse loopback, private, multicast, reserved
                  and other non-public addresses as well. The check runs on the resolved IP address of every delivery.
                  IPv6 addresses with an embedded IPv4 address, e.g. 6to4 or IPv4-mapped, are checked by their IPv4
                  address.</li>
                <li>With <code>HTTP_PROXY</code> or <code>HTTPS_PROXY</code> set, deliveries go through the proxy and
                  only the proxy's address is checked. Set <code>webhooks.ignore_env_proxy = true</code> to connect to
                  the callback host directly, so the check covers its real address.</li>
                <li>Webhook payloads contain the names and versions of all crates, including crates with
                  restricted downloads.</li>
              </ul>
              <b>Signed Deliveries</b><br />
              The optional <i>secret</i> enables signatures following the
              <a href="https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md">
                Standard Webhooks</a> specification. It has to be base64 encoded with an optional <i>whsec_</i>
              prefix and decode to at least 24 bytes, e.g. <code>echo "whsec_$(openssl rand -base64 32)"</code>.
              The secret is never returned by the API, the webhook details only show <i>has_secret</i>.
              Every delivery carries these headers:
              <ul>
                <li><i>webhook-id</i>: Unique id of the delivery. It stays the same across retries, so receivers can
                  use it to drop duplicates.</li>
                <li><i>webhook-timestamp</i>: Unix timestamp of the delivery attempt in seconds.</li>
                <li><i>webhook-signature</i>: Only if a secret is set. <i>v1,</i> followed by the base64 encoded
                  HMAC-SHA256 of <i>{webhook-id}.{webhook-timestamp}.{body}</i>, using the decoded secret as key.</li>
              </ul>
              Webhooks without a secret are delivered unsigned. Any Standard Webhooks library can verify the
              signature. Without a library, the check looks like this:
            </TextBlock>

            <CodeBlock lang="python">
              import base64, hashlib, hmac, time

              def verify(secret: str, headers: dict, body: bytes) -> bool:
                  key = base64.b64decode(secret.removeprefix("whsec_"))
                  msg_id = headers["webhook-id"]
                  timestamp = headers["webhook-timestamp"]
                  # Reject old deliveries to prevent replay attacks
                  if abs(time.time() - int(timestamp)) > 300:
                      return False
                  signed = f"{msg_id}.{timestamp}.".encode() + body
                  expected = base64.b64encode(hmac.new(key, signed, hashlib.sha256).digest()).decode()
                  # The header may contain several space separated signatures
                  return any(
                      hmac.compare_digest(sig.removeprefix("v1,"), expected)
                      for sig in headers["webhook-signature"].split(" ")
                  )
            </CodeBlock>

            <TextBlock>
              Other administration tasks are also performed via API calls:
            </TextBlock>

            <CodeBlock lang="bash">
              # View specific webhook
              curl kellnr_url/api/v1/webhooks/f9e8a090-7144-48ff-89d6-fa774d24f59b \
              -X GET -H "Authorization: Bearer ADMIN-TOKEN"

              # View all
              curl kellnr_url/api/v1/webhooks -X GET -H "Authorization: Bearer ADMIN-TOKEN"

              # Unregister a given webhook
              curl kellnr_url/api/v1/webhooks/f9e8a090-7144-48ff-89d6-fa774d24f59b \
              -X DELETE -H "Authorization: Bearer ADMIN-TOKEN"

              # Test a webhook (sends a dummy payload to the callback_url)
              # A callback status other than 2xx is answered with 502 and named in the
              # error message, the response body of the callback is never returned
              curl kellnr_url/api/v1/webhooks/f9e8a090-7144-48ff-89d6-fa774d24f59b/test \
              -X POST -H "Authorization: Bearer ADMIN-TOKEN"
            </CodeBlock>

            <TextBlock>
              Requests without credentials are answered with 401, requests of users who are not administrators with
              403.
            </TextBlock>

            <SubHeader id="toolchain">Toolchain Server</SubHeader>
            <TextBlock>
              Kellnr can act as a <b>rustup-compatible toolchain distribution server</b>, allowing organizations
              to host private Rust toolchains internally. This enables teams to distribute custom Rust compilers,
              patched toolchains, or approved stable releases through the same infrastructure that hosts their
              private crates.<br />
              <br />
              <b>Features</b>
              <ul>
                <li>Rustup-compatible distribution server (works with <code>RUSTUP_DIST_SERVER</code>)</li>
                <li>Channel management (stable, beta, nightly, or custom channels)</li>
                <li>Multi-target support (x86_64-unknown-linux-gnu, aarch64-apple-darwin, etc.)</li>
                <li>Web UI for toolchain and channel management (Settings → Toolchains)</li>
                <li>Admin-only uploads with public downloads</li>
              </ul>
            </TextBlock>

            <TextBlock>
              <b>Configuration</b><br />
              To enable the toolchain server, set <code>toolchain.enabled = true</code> in your configuration:
            </TextBlock>

            <CodeBlock lang="toml">
              [toolchain]
              enabled = true
              max_size = 500 # Maximum archive size in MB (default: 500)
            </CodeBlock>

            <TextBlock>
              Or via environment variables:
            </TextBlock>

            <CodeBlock lang="bash">
              export KELLNR_TOOLCHAIN__ENABLED=true
              export KELLNR_TOOLCHAIN__MAX_SIZE=500
            </CodeBlock>

            <TextBlock>
              <b>Uploading Toolchains</b><br />
              Toolchains can be uploaded through the Web UI (Settings → Toolchains) or via the API. Each
              toolchain upload requires:
              <ul>
                <li><b>Name</b>: Component name (typically "rust")</li>
                <li><b>Version</b>: Toolchain version (e.g., "1.75.0")</li>
                <li><b>Date</b>: Release date in YYYY-MM-DD format</li>
                <li><b>Target</b>: Target triple (e.g., "x86_64-unknown-linux-gnu")</li>
                <li><b>Channel</b>: Optional channel assignment (e.g., "stable", "nightly")</li>
                <li><b>File</b>: The toolchain archive as a <code>.tar.xz</code> file</li>
              </ul>
            </TextBlock>

            <CodeBlock lang="bash">
              # Upload a toolchain via API (admin authentication required)
              curl -X PUT \
              -F "name=rust" \
              -F "version=1.75.0" \
              -F "target=x86_64-unknown-linux-gnu" \
              -F "date=2024-01-15" \
              -F "channel=stable" \
              -F "file=@rust-1.75.0-x86_64-unknown-linux-gnu.tar.xz" \
              -H "Cookie: kellnr_session_id=YOUR_SESSION" \
              https://kellnr.example.com/api/v1/toolchains
            </CodeBlock>

            <TextBlock>
              Like every Kellnr API, the toolchain API answers errors with the JSON body of the cargo registry API,
              <code>{"errors":[{"detail":"..."}]}</code>.
            </TextBlock>

            <TextBlock>
              <b>Channel Management</b><br />
              Channels map human-readable names (like "stable") to specific toolchain versions. When a user
              runs <code>rustup install stable</code>, rustup requests the <code>channel-rust-stable.toml</code>
              manifest, which Kellnr generates dynamically from the database.<br />
              <br />
              To set or update a channel, use the Web UI or API:
            </TextBlock>

            <CodeBlock lang="bash">
              # Set the stable channel to point to version 1.75.0
              curl -X PUT \
              -H "Content-Type: application/json" \
              -H "Cookie: kellnr_session_id=YOUR_SESSION" \
              -d '{"version": "1.75.0"}' \
              https://kellnr.example.com/api/v1/toolchains/channels/stable
            </CodeBlock>

            <TextBlock>
              <b>Using with Rustup</b><br />
              Once toolchains are uploaded and channels configured, users can install them via rustup by
              setting the <code>RUSTUP_DIST_SERVER</code> environment variable. Toolchains can be installed
              either by channel name or by version number:
            </TextBlock>

            <CodeBlock lang="bash">
              # Point rustup at your Kellnr instance
              export RUSTUP_DIST_SERVER=https://kellnr.example.com/api/v1/toolchains

              # Install by channel name
              rustup install stable

              # Install by version number (no channel assignment needed)
              rustup install 1.75.0

              # Make it permanent in your shell config
              echo 'export RUSTUP_DIST_SERVER=https://kellnr.example.com/api/v1/toolchains' >> ~/.bashrc
            </CodeBlock>

            <TextBlock>
              When installing by channel name (e.g. <code>stable</code>), rustup fetches the manifest
              <code>channel-rust-stable.toml</code> and installs the version that the channel points to.
              When installing by version number (e.g. <code>1.75.0</code>), Kellnr looks up the toolchain
              directly by its version, so the toolchain does not need to be assigned to a channel.
            </TextBlock>

            <CalloutBlock variant="warn">
              The toolchain distribution endpoints do not support authentication. Rustup does not support
              sending authentication headers, cookies, or tokens when downloading from a custom
              <code>RUSTUP_DIST_SERVER</code>. If you need to restrict access, use network-level controls
              such as a reverse proxy, VPN, or IP allowlisting.
            </CalloutBlock>

            <CalloutBlock variant="warn">
              The toolchain server is designed for organizations that need to distribute custom or approved
              Rust toolchains. For most users, the official Rust toolchains from rustup.rs are recommended.
              Only enable this feature if you have a specific need for private toolchain distribution.
            </CalloutBlock>

            <SubHeader id="metrics">Metrics</SubHeader>
            <TextBlock>
              Kellnr can serve its metrics in the <b>Prometheus text format</b> at <code>/metrics</code> on the
              Kellnr port. The endpoint is off by default.
            </TextBlock>

            <TextBlock>
              <b>Enable the endpoint</b><br />
              Enable the endpoint and set a token of at least 32 characters. Kellnr refuses to start if metrics are
              enabled without a token. Create a token with <code>openssl rand -hex 32</code>:
            </TextBlock>

            <CodeBlock lang="toml">
              [metrics]
              enabled = true
              token = "&lt;token&gt;"
            </CodeBlock>

            <TextBlock>
              Or via environment variables, which is preferred for the token:
            </TextBlock>

            <CodeBlock lang="bash">
              export KELLNR_METRICS__ENABLED=true
              export KELLNR_METRICS__TOKEN=&lt;token&gt;
            </CodeBlock>

            <TextBlock>
              <b>Access</b><br />
              A scraper sends the token as <code>Authorization: Bearer &lt;token&gt;</code>. The token only opens the
              metrics. Cargo tokens and UI logins do not open the endpoint. Without a valid token the answer is
              <code>401</code>, with metrics disabled <code>404</code>.
            </TextBlock>

            <TextBlock>
              <b>Prometheus configuration</b><br />
              Store the token in a file readable by Prometheus and reference it in the scrape configuration. If
              <code>origin.path</code> is set, <code>metrics_path</code> is <code>&lt;path&gt;/metrics</code>.
            </TextBlock>

            <CodeBlock lang="yaml">
              scrape_configs:
                - job_name: kellnr
                  scheme: https
                  metrics_path: /metrics
                  authorization:
                    type: Bearer
                    credentials_file: /etc/prometheus/kellnr-metrics-token
                  static_configs:
                    - targets: ["kellnr.example.com"]
            </CodeBlock>

            <TextBlock>
              <b>Available metrics</b>
            </TextBlock>

            <TableBlock>
              <thead>
                <tr>
                  <th scope="col">Name</th>
                  <th scope="col">Type</th>
                  <th scope="col">Labels</th>
                  <th scope="col">Value</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td><code>kellnr_build_info</code></td>
                  <td>gauge</td>
                  <td><code>version</code></td>
                  <td>Always 1; the label holds the Kellnr version</td>
                </tr>
                <tr>
                  <td><code>kellnr_crates</code></td>
                  <td>gauge</td>
                  <td><code>origin</code></td>
                  <td>Number of crates</td>
                </tr>
                <tr>
                  <td><code>kellnr_crate_versions</code></td>
                  <td>gauge</td>
                  <td><code>origin</code></td>
                  <td>Number of crate versions</td>
                </tr>
                <tr>
                  <td><code>kellnr_crate_downloads</code></td>
                  <td>gauge</td>
                  <td><code>origin</code></td>
                  <td>Sum of the download counts</td>
                </tr>
                <tr>
                  <td><code>kellnr_crates_size_bytes</code></td>
                  <td>gauge</td>
                  <td>none</td>
                  <td>Total size of all crate versions; versions of unknown size count as 0</td>
                </tr>
                <tr>
                  <td><code>kellnr_doc_queue_length</code></td>
                  <td>gauge</td>
                  <td>none</td>
                  <td>Rows in the docs build queue</td>
                </tr>
                <tr>
                  <td><code>kellnr_webhook_queue_length</code></td>
                  <td>gauge</td>
                  <td>none</td>
                  <td>Rows in the webhook delivery queue (waiting for the first try or a retry)</td>
                </tr>
                <tr>
                  <td><code>kellnr_users</code></td>
                  <td>gauge</td>
                  <td>none</td>
                  <td>Number of users</td>
                </tr>
                <tr>
                  <td><code>kellnr_http_requests_total</code></td>
                  <td>counter</td>
                  <td><code>route</code>, <code>method</code>, <code>status</code></td>
                  <td>Finished HTTP requests</td>
                </tr>
                <tr>
                  <td><code>kellnr_http_request_duration_seconds</code></td>
                  <td>histogram</td>
                  <td><code>route</code>, <code>method</code></td>
                  <td>Time until the response head is ready</td>
                </tr>
                <tr>
                  <td><code>kellnr_proxy_cache_requests_total</code></td>
                  <td>counter</td>
                  <td><code>result</code></td>
                  <td>crates.io downloads served from Kellnr's storage (hit) or fetched from crates.io (miss)</td>
                </tr>
                <tr>
                  <td><code>kellnr_memory_cache_requests_total</code></td>
                  <td>counter</td>
                  <td><code>origin</code>, <code>result</code></td>
                  <td>Crate file lookups answered by the in-memory cache (hit) or read from the storage (miss)</td>
                </tr>
                <tr>
                  <td><code>kellnr_token_cache_requests_total</code></td>
                  <td>counter</td>
                  <td><code>result</code></td>
                  <td>Token and basic auth lookups answered by the token cache (hit) or not (miss)</td>
                </tr>
              </tbody>
            </TableBlock>

            <TextBlock>
              The label <code>origin</code> is <code>kellnr</code> for own crates and <code>cratesio</code> for proxied
              crates. The label <code>result</code> is <code>hit</code> or <code>miss</code>. The label
              <code>route</code> is the matched route template, for example
              <code>/api/v1/crates/dl/{package}/{version}/download</code>,
              <code>/api/v1/cratesio/dl/{package}/{version}/download</code>,
              <code>/api/v1/crates/{a}/{b}/{package}</code> (sparse index), <code>/api/v1/health</code> or
              <code>/api/v1/ui/crates</code>, and <code>other</code> if no route matched. The label
              <code>method</code> is a standard HTTP method or <code>other</code>. The label
              <code>status</code> is the numeric status code.
            </TextBlock>

            <TextBlock>
              <b>Notes</b>
              <ul>
                <li>Counters start at zero when Kellnr restarts.</li>
                <li>
                  The download totals are gauges read from the database. Use the request counter to calculate
                  rates.
                </li>
                <li>
                  The series of a disabled cache are absent. Both proxy cache series (<code>hit</code> and
                  <code>miss</code>) exist from startup with the value 0.
                </li>
                <li>
                  With several replicas, the database gauges are equal on every replica (aggregate them with
                  <code>max</code>). The counters are per replica (aggregate them with <code>sum</code>).
                </li>
                <li>
                  With <code>origin.path</code> set, the <code>route</code> label omits the prefix and has the same
                  values as without it. Only requests under the prefix are counted.
                </li>
                <li>
                  The memory cache counts only lookups of existing crate files. A lookup that waits for a running
                  load of the same file counts as a hit.
                </li>
              </ul>
            </TextBlock>

            <TextBlock>
              <b>Example queries</b><br />
              Queries for a Grafana dashboard:
            </TextBlock>

            <CodeBlock lang="bash">
              # Requests per second by route
              sum by (route) (rate(kellnr_http_requests_total[5m]))

              # Share of server errors
              sum(rate(kellnr_http_requests_total{status=~"5.."}[5m])) / sum(rate(kellnr_http_requests_total[5m]))

              # 95th percentile latency by route
              histogram_quantile(0.95, sum by (le, route) (rate(kellnr_http_request_duration_seconds_bucket[5m])))

              # Proxy cache hit ratio
              sum(rate(kellnr_proxy_cache_requests_total{result="hit"}[1h])) / sum(rate(kellnr_proxy_cache_requests_total[1h]))
            </CodeBlock>

            <MainHeader id="cli" icon="console">Command Line Interface</MainHeader>
            <TextBlock>
              Kellnr provides a command line interface (CLI) to run and configure the server. The CLI supports
              multiple configuration sources with the following priority (highest to lowest):
              <ol>
                <li>CLI arguments</li>
                <li>Environment variables</li>
                <li>Configuration file</li>
                <li>Default values</li>
              </ol>
            </TextBlock>

            <CodeBlock lang="bash">
              # Show help and available commands
              kellnr --help

              # Show version
              kellnr --version
            </CodeBlock>

            <SubHeader id="cli-start">Start Command</SubHeader>
            <TextBlock>
              The <code>start</code> command starts the Kellnr server. The data directory is required and must be set
              via CLI argument, environment variable, or configuration file.
            </TextBlock>

            <CodeBlock lang="bash">
              # Start Kellnr with data directory
              kellnr start -d /var/lib/kellnr

              # Start with custom port
              kellnr start -d /var/lib/kellnr -p 8080

              # Start with debug logging
              kellnr start -d /var/lib/kellnr -l debug

              # Start with a configuration file
              kellnr -c /etc/kellnr.toml start
            </CodeBlock>

            <SubHeader id="cli-config">Config Command</SubHeader>
            <TextBlock>
              The <code>config</code> command provides utilities for managing Kellnr configuration files.
            </TextBlock>

            <CodeBlock lang="bash">
              # Show current configuration as TOML
              kellnr config show

              # Show configuration with a custom config file
              kellnr -c /etc/kellnr.toml config show

              # Create a default configuration file
              kellnr config init

              # Create configuration file at a specific path
              kellnr config init -o /etc/kellnr.toml
            </CodeBlock>

            <SubHeader id="cli-arguments">CLI Arguments</SubHeader>
            <TextBlock>
              All configuration values can be set via CLI arguments when using the <code>start</code> command.
              CLI arguments take precedence over environment variables and configuration file values.
            </TextBlock>

            <MinorHeader id="cli-global-options">Global Options</MinorHeader>
            <TableBlock>
              <thead>
                <tr>
                  <th scope="col">Argument</th>
                  <th scope="col">Description</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td><code>-c, --config &lt;FILE&gt;</code></td>
                  <td>Path to TOML configuration file</td>
                </tr>
                <tr>
                  <td><code>--help</code></td>
                  <td>Show help information</td>
                </tr>
                <tr>
                  <td><code>--version</code></td>
                  <td>Show version information</td>
                </tr>
              </tbody>
            </TableBlock>

            <MinorHeader id="cli-server-options">Server Options (start command)</MinorHeader>
            <TableBlock>
              <thead>
                <tr>
                  <th scope="col">Argument</th>
                  <th scope="col">Description</th>
                  <th scope="col">Default</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td><code>-d, --registry-data-dir</code></td>
                  <td>Directory where Kellnr stores all data (required)</td>
                  <td>-</td>
                </tr>
                <tr>
                  <td><code>-p, --local-port</code></td>
                  <td>Port where Kellnr listens</td>
                  <td>8000</td>
                </tr>
                <tr>
                  <td><code>--local-ip</code></td>
                  <td>IP address where Kellnr listens</td>
                  <td>0.0.0.0</td>
                </tr>
                <tr>
                  <td><code>-l, --log-level</code></td>
                  <td>Log level (trace, debug, info, warn, error)</td>
                  <td>info</td>
                </tr>
                <tr>
                  <td><code>--log-format</code></td>
                  <td>Log format (compact, pretty, json)</td>
                  <td>compact</td>
                </tr>
                <tr>
                  <td><code>--origin-hostname</code></td>
                  <td>External hostname where Kellnr is reachable</td>
                  <td>127.0.0.1</td>
                </tr>
                <tr>
                  <td><code>--origin-port</code></td>
                  <td>External port (if behind a proxy)</td>
                  <td>8000</td>
                </tr>
                <tr>
                  <td><code>--origin-protocol</code></td>
                  <td>Protocol (http or https)</td>
                  <td>http</td>
                </tr>
              </tbody>
            </TableBlock>

            <MinorHeader id="cli-feature-flags">Feature Flags (start command)</MinorHeader>
            <TableBlock>
              <thead>
                <tr>
                  <th scope="col">Argument</th>
                  <th scope="col">Description</th>
                  <th scope="col">Default</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td><code>--docs-enabled</code></td>
                  <td>Enable automatic rustdoc generation</td>
                  <td>false</td>
                </tr>
                <tr>
                  <td><code>--proxy-enabled</code></td>
                  <td>Enable crates.io proxy cache</td>
                  <td>false</td>
                </tr>
                <tr>
                  <td><code>--metrics-enabled</code></td>
                  <td>Serve Prometheus metrics at /metrics</td>
                  <td>false</td>
                </tr>
                <tr>
                  <td><code>--registry-auth-required</code></td>
                  <td>Require authentication for crate pulls</td>
                  <td>false</td>
                </tr>
                <tr>
                  <td><code>--postgresql-enabled</code></td>
                  <td>Use PostgreSQL instead of SQLite</td>
                  <td>false</td>
                </tr>
                <tr>
                  <td><code>--s3-enabled</code></td>
                  <td>Use S3 storage instead of local filesystem</td>
                  <td>false</td>
                </tr>
                <tr>
                  <td><code>--gcs-enabled</code></td>
                  <td>Use Google Cloud Storage instead of local filesystem</td>
                  <td>false</td>
                </tr>
                <tr>
                  <td><code>--oauth2-enabled</code></td>
                  <td>Enable OAuth2/OIDC authentication</td>
                  <td>false</td>
                </tr>
                <tr>
                  <td><code>--oauth2-enforced</code></td>
                  <td>Make SSO the only way to log in</td>
                  <td>false</td>
                </tr>
                <tr>
                  <td><code>--oauth2-auto-redirect</code></td>
                  <td>Skip the login page and redirect to the identity provider</td>
                  <td>false</td>
                </tr>
              </tbody>
            </TableBlock>

            <TextBlock>
              For a complete list of all CLI arguments, run <code>kellnr start --help</code>. All configuration
              values documented in the <router-link to="#config-values">Config Values</router-link> section
              have corresponding CLI arguments. The argument name follows the pattern
              <code>--section-key</code> (e.g., <code>--postgresql-address</code> for
              <code>[postgresql] address</code>).
            </TextBlock>

            <MainHeader id="configure-cargo" icon="package-variant">Configure Cargo</MainHeader>
            <TextBlock>
              Cargo needs to know about your Kellnr instance to be able to pull and publish crates from
              it.
            </TextBlock>

            <SubHeader id="global-config">Global Configuration</SubHeader>
            <TextBlock>
              To allow all Rust projects on the current system the usage of Kellnr, it needs to be
              registered in your .cargo/config.toml. The advantage of this method is that Kellnr needs to
              be configured only once and can be used from any Rust project from now on this system.<br />
              <br />
              <ul>
                <li>Windows default location: <i>%USERPROFILE%\.cargo\config.toml</i></li>
                <li>Unix default location: <i>$HOME/.cargo/config.toml</i></li>
              </ul>
            </TextBlock>
            <CodeBlock lang="toml">
              # Example .cargo/config.toml
              # The index needs to point to the host where your Kellnr instance runs
              # The token is the authentication token for the user configured in Kellnr
              [registries.kellnr]
              index = "sparse+https://yourkellnrhostname/api/v1/crates/"
              credential-provider = ["cargo:token"]
              token = "yourauthtoken"
            </CodeBlock>

            <SubHeader id="per-proj-config">Per Project Configuration</SubHeader>
            <TextBlock>
              It is possible to configure Kellnr as an additional registry per Rust project. The advantage of
              this method is that the configuration can be checked into git besides the code. If the code is
              checked-out, the registry is already configured and ready to use.<br />
              <br />
              You can add a config file in your current Rust project folder at the root under .cargo or in any
              sub-project.<br />
              <br />

              <ul>
                <li><i>/.cargo/config.toml</i></li>
                <li><i>/projects/.cargo/config.toml</i></li>
                <li><i>/projects/proj1/.cargo/config.toml</i></li>
                <li><i>/projects/proj1/subproj/.cargo/config.toml</i></li>
              </ul>

              Cargo will use the configured registry for the corresponding project.<br />
              <br />
              The config file is the same format as described in the Global Configuration above.
            </TextBlock>

            <SubHeader id="pull-publish-to-kellnr">Pull & Publish to Kellnr</SubHeader>
            <TextBlock>
              To use Kellnr in a Rust project to pull a crate dependency or publish one, you need to configure
              your <i>Cargo.toml</i>.
            </TextBlock>
            <CodeBlock lang="toml">
              # Example Cargo.toml which uses a dependency from Kellnr
              # The registry name has to be the one defined in .cargo/config.toml
              [package]
              authors = ["myauthor"]
              edition = "2021"
              name = "my_crate"
              version = "0.1.0"

              [dependencies]
              my_dep = {version = "1.1.0", registry = "kellnr"}
            </CodeBlock>
            <CodeBlock lang="toml">
              # Example Cargo.toml to publish to Kellnr
              # The publish name has to be the one defined in .cargo/config.toml
              [package]
              authors = ["myauthor"]
              edition = "2021"
              name = "my_crate"
              version = "0.1.0"
              publish = ["kellnr"]

              [dependencies]
              # ... Dependencies ...
            </CodeBlock>
            <TextBlock>Instead of adding the <i>publish</i> field in the <i>Cargo.toml</i> the registry to
              publish to can be set dynamically on cargo <i>publish</i>.
            </TextBlock>
            <CodeBlock lang="bash">
              # Publish to Kellnr by setting the registry to use dynamically
              # The registry name has to be the one defined in .cargo/config.toml
              cargo publish --registry kellnr
            </CodeBlock>
            <TextBlock>
              Like cargo and crates.io, Kellnr treats crate names that only differ in case or in <i>-</i> and
              <i>_</i> as the same crate. The API, the web UI and the hosted docs find a crate under any spelling of
              its name.<br />
              <br />
              Like crates.io, Kellnr rejects a publish if
              <ul>
                <li>the <i>documentation</i>, <i>homepage</i> or <i>repository</i> field is set, but is not an
                  <i>http://</i> or <i>https://</i> URL,</li>
                <li>a new crate name only differs from an existing crate in <i>-</i> and <i>_</i>, e.g.
                  <i>foo_bar</i> if <i>foo-bar</i> exists,</li>
                <li>a new version uses another spelling of the crate name than the existing crate, e.g.
                  <i>mycrate</i> if <i>MyCrate</i> exists,</li>
                <li>the version only differs from an existing version of the crate in its build metadata, e.g.
                  <i>1.0.0+b</i> if <i>1.0.0+a</i> exists.</li>
              </ul>
              Versions that already exist are not affected by these rules. Read-only users cannot publish, yank or
              unyank crates and get 403.<br />
              <br />
              Crate owners and admins can also yank and unyank a version in the web UI, in the <i>Versions</i> tab of
              the crate page. It works like <code>cargo yank</code>: read-only owners cannot do it, and the
              <i>crate_yank</i> and <i>crate_unyank</i> webhooks are sent either way.
            </TextBlock>

            <CalloutBlock variant="warn">
              Older Kellnr versions allowed crates whose names only differ in <i>-</i> and <i>_</i>, e.g.
              <i>foo-bar</i> and <i>foo_bar</i>. If the database holds such crates, the database migration fails
              without changing any data and Kellnr does not start. The error lists the affected crates. Delete all
              but one crate of each group, e.g. in the web UI of the previous Kellnr version, then start the new
              version again.
            </CalloutBlock>

            <SubHeader id="cratesio-proxy-cache">Crates.io Proxy Cache</SubHeader>
            <TextBlock>
              If the <a href="https://crates.io/">crates.io</a> proxy cache mode is enabled (see
              <router-link to="#cratesio-proxy">Crates.io Proxy Cache
              </router-link>), cargo can be configured to use Kellnr
              instead of <a href="https://crates.io/">crates.io</a> as the source for all crates. The official
              cargo documentation for source replacements can be found here: <a
                href="https://doc.rust-lang.org/stable/cargo/reference/source-replacement.html">Source
                Replacement in Cargo</a>. All configuration of the proxy takes place in the same <i>.cargo/config.toml</i>
              file as described above.
            </TextBlock>

            <SubHeader id="pull-specific-crates">Pull only specific Crates from Kellnr Proxy</SubHeader>
            <TextBlock>
              If you want to pull only specific crates from the Kellnr proxy, you can do that by specifying
              the Kellnr crates.io index either per project in the <i>.cargo/config.toml</i> file or globally in
              the <i>~/.cargo/config.toml</i> file.
            </TextBlock>
            <CodeBlock lang="toml">
              # .cargo/config.toml
              # Set the Kellnr crates.io proxy. Important is the path "/cratesio".

              [registries.kellnr-cratesio]
              index = "sparse+https://yourkellnrhostname/api/v1/cratesio/"
            </CodeBlock>
            <TextBlock>
              To pull a crate from the cache, specify Kellnr in the <i>Cargo.toml</i>.
            </TextBlock>
            <CodeBlock lang="toml">
              [package]
              name = "my_crate"
              version = "0.1.0"
              edition = "2021"

              [dependencies]
              # specify the kellnr-cratesio proxy as the source
              git2 = { version ="*", registry = "kellnr-cratesio"}
            </CodeBlock>

            <SubHeader id="replace-cratesio">Replace Crates.io with Kellnr Proxy Cache</SubHeader>
            <TextBlock>
              Instead of specifying for each crate that Kellnr should be used as the source, cargo can replace
              a source with another. To replace crates.io with the Kellnr proxy edit the <i>.cargo/config.toml</i>
              in your project or home folder.
            </TextBlock>
            <CodeBlock lang="toml">
              # .cargo/config.toml
              [source.crates-io]
              replace-with = "kellnr-cratesio"
              [source.kellnr-cratesio]
              registry = "sparse+https://yourkellnrhostname/api/v1/cratesio/"
            </CodeBlock>
            <TextBlock>
              Now, all crates in the <i>Cargo.toml</i> are pulled from the Kellnr proxy instead from
              crates.io, no need to specify Kellnr as the registry anymore.
            </TextBlock>
            <CodeBlock lang="toml">
              [package]
              name = "my_crate"
              version = "0.1.0"
              edition = "2021"

              [dependencies]
              git2 = "*" # Pulled from Kellnr proxy instead of crates.io
            </CodeBlock>

            <MainHeader id="rustdoc" icon="book-open-variant">Rustdoc</MainHeader>
            <TextBlock>
              With <a href="https://doc.rust-lang.org/rustdoc/index.html">rustdoc</a>, the Rust ecosystem has
              a widely adapted solution to document crates. Kellnr is able to host the corresponding
              documentation for a crate, such that no additional web server is needed. Enable automatic rustdoc
              generation
              by setting <code>docs.enabled = true</code> in the config file, the environment variable
              <code>KELLNR_DOCS__ENABLED=true</code>, or the CLI flag <code>--docs-enabled</code>.<br />
              <br />
              <b>Attention</b><br />
              As crates on Kellnr can have dependencies to other crates on Kellnr, it is important that Kellnr
              is able to resolve its own host and trust its own certificate. If you use the rustdoc
              auto-generation feature, make sure Kellnr is able to download from itself. If you installed
              Kellnr yourself, install the latest version of Rust, as rustdoc needs to generate the
              documentation.
            </TextBlock>

            <CodeBlock lang="bash">
              # If you need to inject your own CA certificate into the docker container,
              # mount it like this and update-ca-certificates picks it up automatically:
              docker run --rm -it \
              ... \
              -v your-ca.crt:/usr/local/share/ca-certificates/user-ca.crt:ro

              # If you need to inject the local registry authentication into the container
              # (auth_required=true):
              docker run --rm -it \
              ... \
              -v your-cargo-config.toml:/home/kellnr/.cargo/config.toml:ro
            </CodeBlock>

            <CodeBlock lang="toml">
              # which could look like:
              [registries]
              [registries.kellnr]
              index = "sparse+https://yourkellnrhostname/api/v1/crates/"
              credential-provider = ["cargo:token"]
              token = "yourauthtoken"
            </CodeBlock>

            <CalloutBlock variant="warn">
              To build <i>rustdocs</i>, the <i>crate</i> needs to be compiled. While that happens, arbitrary and
              potentially
              malicious code, included in a dependency, can be executed. Make sure you trust the code you build the docs
              for!
            </CalloutBlock>

            <TextBlock>
              <b>Build Isolation</b><br />
              Kellnr builds the docs of every crate in a separate child process with a cleared environment:
              <ul>
                <li>No <code>KELLNR_*</code> settings or secrets (database password, S3 keys, OAuth2 client secret,
                  admin token) are passed to the build.</li>
                <li>Only the variables cargo and rustup need are kept, e.g. <code>PATH</code>, <code>HOME</code>,
                  <code>RUSTUP_TOOLCHAIN</code>, proxy and certificate variables and cargo's own <code>CARGO_*</code>
                  variables. A registry token passed as <code>CARGO_REGISTRIES_&lt;NAME&gt;_TOKEN</code> to let
                  Kellnr authenticate against its own index is therefore visible to build scripts. Use a token of a
                  dedicated read-only user for it.</li>
                <li>Builds that run longer than <code>docs.build_timeout_seconds</code> (default 30 minutes) are
                  killed together with all processes they started.</li>
              </ul>
              The build still runs as the Kellnr user. It can read every file Kellnr can read, for example the
              config file or the SQLite database (e.g. with <code>include_str!</code>), and it has network access.
              Kellnr only publishes the files rustdoc generates, but the build can write what it reads into the
              generated docs of the crate.
              To confine it, set <code>docs.build_wrapper</code> to a command that wraps the build, e.g.
              <a href="https://github.com/containers/bubblewrap">bubblewrap</a>. The wrapper is followed by the
              Kellnr binary and its arguments. Replace <i>&lt;data_dir&gt;</i> and <i>&lt;cargo_home&gt;</i> with
              your paths:
            </TextBlock>

            <CodeBlock lang="toml">
              [docs]
              build_wrapper = [
                  "bwrap", "--ro-bind", "/", "/", "--tmpfs", "&lt;data_dir&gt;",
                  "--bind", "&lt;data_dir&gt;/doc_queue", "&lt;data_dir&gt;/doc_queue",
                  "--bind", "&lt;cargo_home&gt;", "&lt;cargo_home&gt;", "--tmpfs", "/etc/kellnr",
                  "--dev", "/dev", "--proc", "/proc", "--tmpfs", "/tmp",
                  "--unshare-pid", "--die-with-parent", "--"
              ]
            </CodeBlock>

            <TextBlock>
              Bubblewrap needs unprivileged user namespaces, which Docker's default seccomp profile blocks. Inside
              a container, use a sandbox your container runtime allows or build the docs outside of Kellnr and use
              the <router-link to="#manual-rustdoc">manual upload</router-link>.<br />
              <br />
              <b>Hosted Docs</b><br />
              Docs are served from the same origin as the web UI with a restrictive Content Security Policy and in
              a sandbox: scripts in docs pages cannot call the Kellnr API, open popups or frames, or submit forms.
              Links that open a new window, like the "Run" button of rustdoc's playground integration, do not work in
              hosted docs.<br />
              <br />
              <b>Build History</b><br />
              The <i>Doc queue</i> page lists the crates waiting for a build and the latest finished builds with
              their status: succeeded, failed or timed out. Everyone who can see a crate sees its builds. Only
              admins and owners of the crate see the output of a failed build. Admins and owners who are not
              read-only can queue it again from the page.
              Failures not caused by the crate, e.g. storage or database errors, only appear in the Kellnr log.
              <code>docs.build_history_size</code> sets how many builds Kellnr keeps (default 100, 0 keeps none).
            </TextBlock>

            <SubHeader id="rustdoc-features">Crate Features</SubHeader>
            <TextBlock>
              By default, Kellnr generates the rustdocs with all features of the crate enabled. If some features
              of your crate are mutually exclusive, the build fails and no documentation is generated. In this
              case, configure the features in the <code>[package.metadata.docs.rs]</code> table of your
              <code>Cargo.toml</code>, the same table <a href="https://docs.rs/about/metadata">docs.rs</a> uses.
              Kellnr supports the following keys:
              <ul>
                <li><code>all-features</code>: Enable all features. Defaults to <code>true</code>.</li>
                <li><code>features</code>: List of features to enable.</li>
                <li><code>no-default-features</code>: Disable the default features. Defaults to
                  <code>false</code>.</li>
              </ul>
              <b>Attention</b><br />
              Unlike docs.rs, where <code>all-features</code> defaults to <code>false</code>, Kellnr enables all
              features unless you set <code>all-features = false</code> explicitly. Other docs.rs keys like
              <code>rustdoc-args</code> or <code>targets</code> are ignored.
            </TextBlock>
            <CodeBlock lang="toml">
              [package.metadata.docs.rs]
              # Build the docs only with the default features and "tls-rustls"
              all-features = false
              features = ["tls-rustls"]
            </CodeBlock>

            <SubHeader id="manual-rustdoc">Manual Rustdoc Upload</SubHeader>
            <TextBlock>
              Besides the automatic rustdoc generation, an API exists to upload a pre-generated rustdoc for a
              specific crate version. This is useful if the auto-generation is disabled and custom docs need
              to be uploaded.<br />
              <br />
              The first step is to generate the crate documentation as usual.
            </TextBlock>
            <CodeBlock lang="bash">
              # Generate documentation for your crate
              cargo doc
            </CodeBlock>
            <TextBlock>
              Next, zip and upload the documentation to Kellnr.
            </TextBlock>
            <CodeBlock lang="bash">
              # Package documentation for the upload
              cd ./target
              zip -r doc.zip ./doc
              # Upload documentation to Kellnr --> Replace values in brackets
              curl -H "Authorization: {authorization token}" http://{Kellnr host}/api/v1/docs/{crate name}/{crate
              version} --upload-file {docs archive}
            </CodeBlock>
            <TextBlock>
              To upload the documentation, Kellnr checks that a crate with a corresponding version exists and
              that the user has the right to upload the documentation. If no crate with the correct version
              exists, the upload will fail. The authorization mechanism for uploading documentation is the
              same like it is used for crates. The user needs an authentication token that is associated with
              an owner of the package or with an admin user to be able to upload the documentation.<br />
              <br />
              If a rustdocs for the corresponding version of a crate are found, Kellnr adds a link to the UI
              for the crate.<br />
              <br />
              The rustdocs of a crate with restricted downloads are only served to users who are allowed to download
              the crate, see <router-link to="#authentication">Authentication</router-link>.<br />
              <br />
              Read-only users cannot upload docs and get 403. An archive larger than <code>docs.max_size</code> is
              rejected with 413. Unpacked, a docs archive may be at most 20 times as large as
              <code>docs.max_size</code> and contain at most 1000 files per MB of <code>docs.max_size</code>. Larger
              archives are rejected with 400. Symbolic links in the archive are skipped.
            </TextBlock>

            <MainHeader id="backup" icon="backup-restore">Backup</MainHeader>
            <TextBlock>
              Kellnr stores all data in one folder. The data directory can be configured via the config file
              (<code>registry.data_dir</code>), environment variable (<code>KELLNR_REGISTRY__DATA_DIR</code>),
              or CLI argument (<code>-d</code> / <code>--registry-data-dir</code>). To backup Kellnr, simply
              backup the data folder. The data folder contains all data needed to restore Kellnr. It is recommended to
              backup the data folder regularly, as it contains all uploaded crates and the SQLite database. If you use
              PostgreSQL instead, do not forget to backup the database separately. Likewise, if you enable
              <router-link to="#config-s3">S3</router-link> or
              <router-link to="#config-gcs">GCS storage</router-link>, your uploaded crates are stored in the
              configured buckets rather than the data folder — back those up separately as well.
            </TextBlock>
          </div>
        </div>
      </div>
    </section>
    <!-- Documentation End -->
  </div>
</template>

<style scoped>
/* Quick-jump navigation for the Config Values groups */
.config-jump {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.5rem;
  margin: 1rem 0 1.5rem;
  padding: 0.85rem 1rem;
  background: var(--color-surface-muted);
  border: 1px solid var(--color-border);
  border-radius: 8px;
}

.config-jump-label {
  font-size: 0.8rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: var(--color-text-subtle);
  margin-right: 0.25rem;
}

.config-jump a {
  font-size: 0.85rem;
  color: var(--color-accent);
  text-decoration: none;
  padding: 0.15rem 0.6rem;
  border: 1px solid var(--color-border-strong);
  border-radius: 999px;
  background: var(--color-surface);
  transition: all 0.2s ease;
}

.config-jump a:hover {
  background: var(--color-accent);
  color: var(--color-accent-contrast);
  border-color: var(--color-accent);
}

/* Simple two-column grid layout */
.doc-layout {
  display: grid;
  grid-template-columns: 250px minmax(0, 1fr);
  gap: 2rem;
  align-items: start;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1.5rem;
}

/* Content column */
.doc-content {
  min-width: 0;
  max-width: 100%;
  /* Long inline commands and paths would otherwise widen the page on phones. */
  overflow-wrap: break-word;
}

/* Offset anchor jumps so targets aren't hidden behind the sticky 64px navbar. */
.doc-content :deep([id]) {
  scroll-margin-top: 80px;
}

/* Mobile TOC (collapsible) — hidden on desktop, shown < 992px */
.toc-mobile {
  display: none;
}

.toc-mobile-toggle {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  padding: 0.7rem 1rem;
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--color-accent);
  background: var(--color-surface-muted);
  border: 1px solid var(--color-border);
  border-radius: 8px;
  cursor: pointer;
}

.toc-mobile-toggle .mdi {
  font-size: 1.15rem;
}

.toc-mobile-panel {
  position: absolute;
  top: calc(100% + 0.4rem);
  left: 0;
  right: 0;
  z-index: 40;
  padding: 0.75rem 1rem;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: 8px;
  box-shadow: 0 8px 24px var(--color-shadow);
  max-height: 65vh;
  overflow-y: auto;
}

/* Hide desktop TOC on mobile, show the collapsible one instead */
@media (max-width: 991px) {
  /* minmax(0, ...) lets wide code blocks scroll instead of widening the page */
  .doc-layout {
    grid-template-columns: minmax(0, 1fr);
  }

  .toc-sidebar {
    display: none;
  }

  /* Not sticky: below the sticky navbar it would cover too much of a small screen. */
  .toc-mobile {
    display: block;
    position: relative;
    z-index: 30;
    margin: 0 1.5rem 1.25rem;
  }
}

/* Sticky sidebar */
.toc-sidebar {
  position: -webkit-sticky;
  position: sticky;
  top: 100px;
  max-height: calc(100vh - 120px);
  overflow-y: auto;
  padding: 1rem;
  background: var(--color-surface-muted);
  border-radius: 8px;
  border: 1px solid var(--color-border);
}

.toc-title {
  font-size: 1rem;
  font-weight: 600;
  color: var(--color-accent);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 0.75rem;
  padding-bottom: 0.5rem;
  border-bottom: 2px solid var(--color-accent);
}

/* Scrollbar styling for TOC */
.toc-sidebar::-webkit-scrollbar {
  width: 4px;
}

.toc-sidebar::-webkit-scrollbar-track {
  background: transparent;
}

.toc-sidebar::-webkit-scrollbar-thumb {
  background: var(--color-border-strong);
  border-radius: 2px;
}

.toc-sidebar::-webkit-scrollbar-thumb:hover {
  background: var(--color-text-subtle);
}
</style>
