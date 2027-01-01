# Linux Tools

> Note:
> For a quicker setup, download the build.sh file and run this inside the folder you downloaded the script.
```bash
chmod +x build.sh
./build.sh
```
> It isnt tested so run it with sudo if the script runs into a permission error

A collection of lightweight, keyboard-friendly Bash and Python CLI utilities built for Ubuntu Linux and placed in `~/.local/bin`.

## Included Tools

| Tool | Language | Description |
| :--- | :--- | :--- |
| `syspulse` | Bash | Prints a quick snapshot of host, OS, kernel, uptime, RAM, GPU, and root disk usage. |
| `portwatch` | Bash | Lists active listening TCP/UDP sockets and processes, with optional filtering. |
| `mkscript` | Python 3 | Scaffolds a new executable `.sh` or `.py` script with boilerplate and `+x` permissions. |
| `exe` | Bash | Shortcut for `chmod +x` on one or more files. |
| `deexe` | Bash | Shortcut for `chmod -x` on one or more files. |
| `Read` | Bash | Shortcut for `chmod +r` (capitalized to avoid clashing with Bash's built-in `read`). |
| `deRead` | Bash | Shortcut for `chmod -r` on one or more files. |
| `write` | Bash | Shortcut for `chmod +w` on one or more files. |
| `dewrtie` | Bash | Shortcut for `chmod -w` on one or more files. |
| `stbit` | Bash | Shortcut for `chmod +t` (sets the sticky bit on directories/files). |
| `group` | Bash | Wrapper for managing Linux groups, memberships, and file/folder group permissions. |
| `Clear` | Bash | Empties file contents (0 bytes) or clears folder contents without deleting the target itself (capitalized to avoid clashing with the terminal `clear` command). |

## Installation

1. Clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. Create `~/.local/bin` if it doesn't exist and copy the tools over:
   ```bash
   mkdir -p ~/.local/bin
   cp syspulse portwatch mkscript exe deexe Read deRead write dewrtie stbit group Clear ~/.local/bin/
   chmod +x ~/.local/bin/*
   ```

3. Make sure `~/.local/bin` is in your `PATH`:
   ```bash
   echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
   source ~/.bashrc
   ```

## Usage Examples

### System & Scripting
```bash
syspulse                    # Show system hardware & resource snapshot
portwatch                   # List all listening ports
portwatch 25565             # Filter listening ports by port or process name
mkscript mytool.sh          # Create an executable Bash script
mkscript helper.py          # Create an executable Python 3 script
```

### Permission Shortcuts
All permission shortcuts accept multiple files or folders at once:
```bash
exe script.sh               # Add execute permission (chmod +x)
deexe script.sh             # Remove execute permission (chmod -x)
Read file1.txt file2.txt    # Add read permission (chmod +r)
deRead secret.txt           # Remove read permission (chmod -r)
write config.json           # Add write permission (chmod +w)
dewrtie archive.txt         # Remove write permission (chmod -w)
stbit shared_folder         # Add sticky bit (chmod +t)
```

### Group Management (`group`)
```bash
group list                          # List all system groups
group info sudo                     # Show GID and members of a group
group user kiksosus                 # Show groups a user belongs to
group create devs                   # Create a new group
group delete devs                   # Delete a group
group rename devs developers        # Rename a group
group setgid developers 1500        # Change a group's GID
group add kiksosus developers       # Add a user to a group
group remove kiksosus developers    # Remove a user from a group
group admin kiksosus developers     # Set a group administrator

# File & folder group permissions
group own developers project_dir    # Set group owner (chgrp)
group grant rwx shared_dir          # Add group permissions (chmod g+rwx)
group revoke w notes.txt            # Remove group permissions (chmod g-w)
group setperm rx script.sh          # Set exact group permissions (chmod g=rx)
```

### Clearing Contents (`Clear`)
```bash
Clear log.txt                       # Truncate file to 0 bytes (asks for confirmation)
Clear temp_dir                      # Delete everything inside temp_dir (asks for confirmation)
Clear -y cache_dir debug.log        # Skip confirmation prompt
```

## Notes
- `Read` and `Clear` use a capital first letter intentionally so they don't override Bash's built-in `read` command or the terminal `clear` command.
- `write` overrides the standard Linux `write` command when `~/.local/bin` is listed before `/usr/bin` in your `PATH`.
- `Clear` is destructive—always double-check paths before confirming or using `-y`.

## License
MIT
