Steps to install rust

1. Install the tools

Rust: go to https://rustup.rs and follow the instructions (on Windows you download rustup-init.exe). 

Then check it worked:

cli:
rustc --version
cargo --version

Install git if you don't have it installed on your system:

Git: install from https://git-scm.com if you don't have it, then set your identity:

cli:
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

GitHub account: sign up at github.com if you haven't already.

Pre-req for VS Code:

VS Code extensions: install rust-analyzer (essential), CodeLLDB (debugging), and optionally Even Better TOML and Error Lens.

2. Create your learning repo

In VS Code, open the terminal (Ctrl+`) and run:

bash:

mkdir rust-learning
cd rust-learning
git init
cargo new 'your_project_name'

Every project or topic gets its own cargo new project inside this one repo, so it stays organized:

rust-learning/
├── README.md          # your progress log
├── your_project_name/
├── ownership/
├── structs/
└── ...

Add a .gitignore in the root so build files don't get uploaded:

target/

3.Connect it to GitHub:

On GitHub, click New repository, name it rust-learning, and leave it empty (no README).
Back in your terminal:

git add .
git commit -m "Initial commit: first Rust project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/rust-learning.git
git push -u origin main

GitHub will ask you to sign in. In VS Code a browser window usually pops up, or you can use a Personal Access Token as the password.

You can also use VS Code's Source Control tab (the branch icon in the sidebar) to stage, commit, and push with buttons instead of commands.

4. What to learn from
The Rust Programming Language ("The Book"): free at doc.rust-lang.org/book. It's the best starting point.

Rustlings: small exercises that you fix until they compile. Install with cargo install rustlings, and keep it in your repo too.

Rust by Example: good for quick reference.

5. Daily Updates

bash
cargo run          # run your code
cargo test         # run tests
git add .
git commit -m "Finish chapter 4: ownership exercises"
git push