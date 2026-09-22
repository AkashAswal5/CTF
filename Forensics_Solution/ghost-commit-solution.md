unzip  ghost-commit.zip
 password: dragon
 
 git status
-  see all commit including deleted one
 git fsck --full --no-reflogs --unreachable
 
git log --oneline --all

git reflog --all
git fsck --full --no-reflogs --unreachable


git show 633f5a
![[Pasted image 20260908051818.png]]

git show 26b4d93 
	migration/README.old 

git show 33352d4
	migration/migration.conf

![[Pasted image 20260908050947.png]]

git show  6687869
	migration/legacy_payload.enc

![[Pasted image 20260908052352.png]]

git show 6687869:migration/legacy_payload.enc > legacy_payload.enc

git show  9f9271a 
	migration/README.old

git show  aa2b675 
 migration/verify.sh

Hidden password [git history]: nightshift_reactor_17 

-------------
 ## decrypt legacy_payload.enc file

openssl enc -d -aes-256-cbc \
  -pbkdf2 \
  -in legacy_payload.enc \
  -out legacy_payload.tar.gz \
  -pass pass:'nightshift_reactor_17'

gzip compressed data
tar -xzf legacy_payload.tar.gz 

xxd -r -p final.dat
Infobahn{GHOST_COMMIT_WAS_NEVER_GONE}



