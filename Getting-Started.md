# Setup
Start by configuring your system with the prerequisites.
### Windows
1. Install [Rustup](https://www.rust-lang.org/tools/install)
2. Update Rustup to the latest version using command line.  
    `rustup update`
3. Clone the repository.  
    `git clone https://github.com/STQZ/mhrice-dark`
4. CD into the directory and build using Cargo. The --release tag is used to include optimizations in Windows to prevent stack overflow errors.  
    `cargo build --release`

### Linux
1. Install Rustup.  
    `curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh`
2. Make sure other required packages are installed on your distro. For example, Manjaro requires the following to be installed:  
    `sudo pamac install gcc cmake pkgconf`
3. Clone the repository.  
    `git clone https://github.com/STQZ/mhrice-dark`
4. CD into the directory and build using Cargo. The --release tag may be used to include optimizations, and the resulting program will perform functions more quickly.  
    `cargo build (--release)`