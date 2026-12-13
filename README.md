# Company-shared-folder-using-Linux--1777-Sticky-Bit
Linux project to control department access using Users, Groups and Permissions (2770)

# Linux 1777 Sticky Bit Project - Company Shared Folder

## What Problem Are We Solving?
In a company, everyone needs to share a folder. Everyone should be able to create files, but no one should be able to delete another person's file.

Normal 777 permission allows everyone to delete everyone's files. That is dangerous.

Solution: 1777 + Sticky Bit (t)

## Project Structure
company/
├── ICT/  -> Group: ict, User: Anthony
└── IT/   -> Group: it, User: Etini

## What I Did

### 1. Create Directories
mkdir company
mkdir company/ICT company/IT

### 2. Apply 1777 Sticky Bit
chmod 1777 company/ICT
chmod 1777 company/IT
ls -ld company/ICT company/IT
# Result: drwxrwxrwt - the 't' is the sticky bit

### 3. Create Groups and Users
sudo groupadd ict
sudo groupadd it
sudo useradd -m Anthony
sudo useradd -m Etini
sudo usermod -aG ict Anthony
sudo usermod -aG it Etini

### 4. Give Group Ownership (chgrp not chown)
sudo chgrp ict company/ICT
sudo chgrp it company/IT
# I used chgrp because I wanted to keep myself as owner, only change the group.
# chown root:it would have made root the owner.

## Testing - The Proof

### Test 1: Anthony creates in his folder
sudo -u Anthony touch ICT/Anthony_file.txt
# ✅ Success

### Test 2: Etini creates in Anthony's folder
sudo -u Etini touch ICT/Etini_file.txt
# ✅ Success - 1777 allows Others to write

### Test 3: Etini tries to delete Anthony's file
sudo -u Etini rm ICT/Anthony_file.txt
# ❌ rm: cannot remove 'Anthony_file.txt': Operation not permitted
# ✅ Sticky Bit blocked him!

### Test 4: Anthony creates in Etini's folder (IT)
sudo -u Anthony touch IT/Anthony_in_IT.txt
# ✅ Success

### Test 5: Anthony deletes his OWN file
sudo -u Anthony rm ICT/Anthony_file.txt
# ✅ Success - Owner can delete his own file

## What I Learned
- 1777 = 777 + Sticky Bit (1)
- 777 = Everyone can read, write, execute
- Sticky Bit (t) = Only owner can delete his own file
- chgrp = Change group only, chown = Change owner
- sudo -u user = Run command as another user
- su - user = Needs password, sudo does not
- Linux is case-sensitive: Etini is not etini
- How to fix when stuck in `>` prompt: Press Ctrl + C

## Real World Use
This is how /tmp works on every Linux server. All users can create temp files, but no one can delete another user's files.

## Cleanup
sudo userdel Anthony
sudo userdel Etini
sudo groupdel ict
sudo groupdel it
rm -r company
