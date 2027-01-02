# Linux File Permissions & Security Basics

## Permission Types
* **r (Read):** View file contents or list directory.
* **w (Write):** Modify file contents or create/delete files.
* **x (Execute):** Run a file/script or enter a directory.

## Permission Groups
* **Owner (u):** The user who owns the file.
* **Group (g):** Users in the same group.
* **Others (o):** Everyone else on the system.

## Commands
* `ls -l` — View permissions of files.
* `chmod 755 file.sh` — Sets rwxr-xr-x (Owner: rwx, Group: r-x, Others: r-x).
* `chown user:group file` — Changes file ownership.

## Security Relevance
* Principle of Least Privilege: Avoid `777` (world-writable) permissions on sensitive files.
* Scripts should only be executable by authorized users.
