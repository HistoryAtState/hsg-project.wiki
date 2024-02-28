# Update your history.state.gov Development Environment (Draft for moving folks to Docker)

These directions assume you have a [fully configured](setup) history.state.gov Development Environment and that you need to update your system so that it contains the latest operating system, software dependencies, core applications, and configurations.

> Note: The changes described in this draft version of our "Update" document mark the most significant change to the HSG Development Environment in years. Namely, they change the way we interact with eXist-db. Instead of running eXist directly as an application, we will install it through an application called Docker. 

## Install system updates

1. From the Apple menu  in the top-left corner of your screen, choose `System Settings`. Click `General` in the sidebar, then click `Software Update` on the right. Or in earlier versions of macOS, choose Apple menu  > `System Preferences`, then click `Software Update`.

1. Open the App Store (using the Spotlight (🔍) icon in the menu bar, search for `App Store`; or in Finder, select `Go` > `Applications`, and find `App Store` in the list of applications), select the `Updates` tab, and install all available updates. 

## Update the Apple Developer Command Line Tools

1. After installing all system updates, you will need to install the current version of the Apple Developer Command Line Tools. To do so, open Terminal (using Spotlight, search for `Terminal`; or in Finder, select `Go` > `Utilities`), and paste in the following command:

        xcode-select --install

1. If this command returns a message that says, `error: command line tools already installed`, then you can skip to the next step. Otherwise, you will see a dialog window with 3 buttons. Select `Install`, and let the installation complete. Or, it might tell you that you already have these tools installed, in which case you should proceed.

## Update Homebrew

1. We need to update Homebrew. To do so, enter the following command: 

        brew update && brew upgrade

    This may take several minutes if it's been a long time since you've performed this action. 

## Update HSG software dependencies

1. With Homebrew updated, we will use it to make sure you have all of the HSG software dependencies installed. Run the following commands to remove old software that is no longer needed and install our new required software:

        brew uninstall --zap exist-db temurin8

        brew install --cask docker zulu11

    If prompted, enter the password for your the user account on your Mac. If any of the applications are already installed, Homebrew will skip them, retaining the existing installation. 

1. We are no longer using the "nvm" utility. The official directions for uninstalling it can be found at https://github.com/nvm-sh/nvm?tab=readme-ov-file#uninstalling--removal, but here are directions adapted for our systems.

        nvm_dir="${NVM_DIR:-~/.nvm}"

        nvm unload

        rm -rf "$nvm_dir"

    Then, run the following command to open the `.zshrc` file in oXygen:

        open -a "Oxygen XML Editor" ~/.zshrc

    In oXygen, delete the following 3 lines which should appear toward the end of the file:

        export NVM_DIR="$HOME/.nvm"
        [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
        [ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion

    Then save and close the `.zshrc` file.

1. Run `brew doctor` to check your Homebrew installation, and follow any instructions to resolve problems that it reports. Keep running `brew doctor` until it reports:

    > Your system is ready to brew.

    Sometimes the problems reported by `brew doctor` are inscrutable. Contact Joe if you are unable to decipher these.

1. Make sure that the following icons are in your Dock: Docker, oXygen XML Editor, GitHub Desktop, and OpenVPN Connect. If any are not there, go to Finder, and select `Go > Applications`, and drag the respective applications' icons into the dock. (It's likely that the icons of updated apps will disappear from your Dock as a result of the command above, due to [a known issue with Homebrew](https://github.com/Homebrew/homebrew-cask/issues/102721).)

## Set up eXist using Docker Desktop

Instead of starting eXist via a Dock icon, we will now use Docker Desktop, a utility that encapsulates applications and their dependencies. These steps will provide you with a fully encapsulated instance of history.state.gov, which is ready to start with all packages and data pre-installed. 

> Note: The steps in this segment of the directions will trigger a large download, of approximately 15 GB. Please be sure you have a fast broadband connection before beginning.

1. Start Docker Desktop from the icon in your Dock. 

1. Advance through the setup screens, accepting the terms of service, using recommended settings, and installing the recommended "Rosetta" software update. 

1. When prompted to log into Docker Hub, select skip.

1. When prompted to complete survey, select skip.

1. This completes the first time steps for starting Docker Desktop, and you will be looking at Docker Desktop's "Dashboard" screen.

1. In the Search field at the top of Docker Desktop's Dashboard, enter `joewiz/hsg-project`, and an entry will appear beneath the `Images` tab, labeled `joewiz/hsg-project`. Select the `Pull` button to the right of this entry. This will trigger the download of the hsg-project image, containing eXist and the HSG code and data repositories.

1. When the image has finished downloading, notice that the Images tab now contains an entry, called `joewiz/hsg-project`. Toward the right side of this entry, click on the triangle-shaped icon.

1. A dialog window, "Run a new container" will appear. Click on `Optional settings` to reveal a form. Enter these values:

    - `Container name`: `hsg-project-1.0`
    - `Ports`: In these 2 fields, enter:
        - `8080`
        - `8443`
    - Leave the `Volumes` and `Environmental Variables` fields blank.

1. Select the `Run` button

1. Select the `Containers` tab in the left sidebar and find the container named `hsg-project-1.0`. The icons in this entry's `Actions` section let you start and stop eXist via the triangle-shaped icon (which starts the image) and square-shaped icon (which stops it).

## Set up eXist

1. With the hsg-project-1.0.0 image started, open http://localhost:8080/exist

1. Select Dashboard, log in with username `admin` and a blank password, and select Package Manager > Available, and install the "Shared Resources"

1. Now eXist is ready for you to deploy packages like `frus`, etc. However, instead of deploying all, we now must install packages one at a time.

> Note: These directions do not allow us to build and deploy hsg-shell yet.