approach
one folder -> contain files and image in Git history , that image contain flag in rot5 then base64 encoded in image comment, and there is code in git history, like 10 commit and image is in between some commit and user need to find that image through git history.

then we will encrypt this git history and convert into zip , this zip we will give to user



Iron man.jpg
secret.txt
config/legacy/
notes/migration.md


7z archive
    ↓
ironman17
    ↓
Git forensics


Encrypted ZIP
     │
     ▼
Extract lazydirectory
     │
     ▼
Inspect README
     │
     ▼
Notice "looking backwards"
     │
     ▼
git log / git log --all
     │
     ▼
Discover deleted files
     │
     ├── office.jpg
     ├── server-room.jpg
     ├── archive.jpg
     │
     └── Iron man.jpg
              │
              ▼
       Recover deleted image
              │
              ▼
        steghide info
              │
              ▼
     Need extraction password
              │
              ▼
    Investigate old Git commit
              │
              ▼
   iron + arc_reactor + 17
              │
              ▼
   ironman_arc_reactor_17
              │
              ▼
       steghide extract
              │
              ▼
          secret.txt
              │
              ▼
          Base32 decode
              │
              ▼
             ROT13
              │
              ▼
   Infobahn{I_AM_IRONMAN}
   InFoBAHn{I_AM_IronMAn}


# HIDE
echo -n "Infobahn{I_AM_IRONMAN}" | tr 'A-Za-z' 'N-ZA-Mn-za-m' | base32 > secret.txt
steghide embed -cf "Iron man.jpg" -ef secret.txt -sf "Iron man.jpg" -p "ironman_arc_reactor_17"

# EXTRACT
steghide extract -sf "Iron man.jpg" -p "ironman_arc_reactor_17"
base32 -d secret.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'

KZQXGYTPNZ2WC62WL5HFUX2WIVBECWSOIF6Q====

7z a -t7z lazydirectory.7z ./lazydirectory -mhe=on -p
ironman17

# extract zip
7z x lazydirectory.7z -octf_test

