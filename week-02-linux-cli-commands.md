# Week 2: Linux and CLI Commands

Page: <https://cosc2767-systems-deployment-and-opertations-guide.pages.dev/sub_pages/week-2-linux-cli-lab.html>

## Concise description

Develop practical Bash fluency: navigation, files, redirection, search, pipelines, Nano, scripts, permissions, packages, dataset organization, log forensics, and evidence-driven command-line investigation.

The page says “nine hands-on challenges” but contains headings **Challenge 0 through Challenge 9**, plus two Mini challenges. Challenge 0 is the foundation walkthrough; Challenges 1-9 are the nine later challenges.

## Challenge 0: CLI foundations

**Goal.** Practise `pwd`, `ls`, `cd`, `mkdir`, `touch`, `cat`, `cp`, `mv`, `rm`, redirection, `grep`, `find`, wildcards, `wc`, pipes, history, Nano, executable scripts, OS inspection, and package installation.

**Solution and main lessons.** Work in a disposable directory and apply these patterns:

```bash
mkdir -p ~/my_new_folder/{folder1,folder2}
cd ~/my_new_folder
touch file1.txt file2.txt
echo 'first line' > file1.txt       # overwrite/truncate
echo 'second line' >> file1.txt     # append
cp file1.txt folder1/
mv file2.txt folder2/
grep -r 'text' .
find ~ -name '*.txt'
wc -w file1.txt
grep 'line' file1.txt | wc -l
```

Bare `rm <directory>` normally refuses a directory; `rm -rf` recursively force-removes it and has no undo. `.` is the current directory and `..` its parent. `find` searches recursively; `ls *.txt` expands names only in the current directory. A pipe sends one command's standard output to the next command's standard input.

Create the required Java-style source tree:

```bash
#!/bin/bash
mkdir -p src/main/java src/main/resources
touch src/main/java/Main.java
touch src/main/resources/application.properties
```

`bash my_bash_script.sh` needs the file to be readable. Direct execution also needs a shebang and execute permission:

```bash
chmod u+x my_bash_script.sh
./my_bash_script.sh
```

Ubuntu installs packages with `apt`; Fedora normally uses `dnf`. `finger` may be unavailable in current repositories.

**Alternative.** A GUI file manager/editor is faster for casual work but does not teach remote administration or composable automation. Python can perform all operations but is excessive when standard shell commands are the subject.

## Challenge 1: Create directories and copy files

**Goal.** Create three directories and files, add `Hello`, `Bonjour`, and `Hallo`, copy each file into the next directory, then save names of all files containing `Hallo` to `hallo.txt`.

```bash
mkdir bash_learning && cd bash_learning
mkdir dir1 dir2 dir3
touch dir1/file1.txt dir2/file2.txt dir3/file3.txt
echo 'Hello' >> dir1/file1.txt
echo 'Bonjour' >> dir2/file2.txt
echo 'Hallo' >> dir3/file3.txt
cp dir1/file1.txt dir2/
cp dir2/file2.txt dir3/
cp dir3/file3.txt dir1/
grep -rl --exclude=hallo.txt 'Hallo' . > hallo.txt
cat hallo.txt
```

Expected matches are `./dir1/file3.txt` and `./dir3/file3.txt`. Excluding the output file prevents a rerun from matching `hallo.txt` itself.

**Alternative.** `find . -type f -exec grep -l 'Hallo' {} +` offers finer file filtering, but recursive `grep` is clearer for this small tree.

## Challenge 2: Working with text files

**Goal.** Download Shakespeare, count lines/words, compare exact mentions of five names, rank them, and total them.

```bash
curl -L https://www.gutenberg.org/files/100/100-0.txt -o shakespeare.txt
wc -l shakespeare.txt
wc -w shakespeare.txt
grep -o 'Romeo' shakespeare.txt | wc -l
grep -o 'Juliet' shakespeare.txt | wc -l
grep -Eo 'Romeo|Juliet|Macbeth|Hamlet|Duncan' shakespeare.txt |
  sort | uniq -c | sort -nr
grep -Eo 'Romeo|Juliet|Macbeth|Hamlet|Duncan' shakespeare.txt | wc -l
```

At review time, exact case-sensitive substring matching produced 963,436 words, 196,022 lines, and: Romeo 151, Hamlet 110, Juliet 81, Macbeth 79, Duncan 19; total 440. Gutenberg may update the file, so method matters more than frozen totals. `grep -iwo` would answer a different question: case-insensitive whole words.

**Alternative.** `awk` or Python can count every name in one pass and normalize punctuation/case, but this challenge deliberately practises `grep`, `sort`, `uniq`, and pipelines.

## Challenge 3: Set up a project folder

**Goal.** Make `my_script.sh` create the displayed `data`, `app`, `scripts`, and `notebooks` project tree and files.

```bash
#!/bin/bash
set -e
mkdir -p data/raw/{cat,dog} data/{train,test,validation} \
  app/blueprints/home_page app/{static,templates} scripts notebooks
touch app/blueprints/home_page/blueprint.py \
  app/static/{styles.css,index.js} \
  app/templates/{base.html,home.html} \
  app/{app.py,.gitignore} \
  scripts/{preprocess.py,model.py,train.py}
```

Run `bash my_script.sh`; verify with `tree -a`. Optionally use `chmod u+x my_script.sh && ./my_script.sh`.

**Alternative.** Project generators or cookiecutter templates are better for standardized real projects, but hide the filesystem and scripting lesson. Brace expansion is concise here but can be less readable to beginners.

## Challenge 4: Sort an image dataset

**Goal.** Download and extract 10 cat and 10 dog images, then move them quickly into `SORTED_DATA/cat` and `SORTED_DATA/dog`.

```bash
curl -L -o small_cat_dog.zip \
  https://raw.githubusercontent.com/TomHuynhSG/public_datasets/master/small_cat_dog_dataset.zip
sudo apt install unzip -y       # Fedora: sudo dnf install unzip
unzip small_cat_dog.zip
mkdir -p SORTED_DATA/{cat,dog}
mv DATA/cat* SORTED_DATA/cat/
mv DATA/dog* SORTED_DATA/dog/
find SORTED_DATA/cat -type f | wc -l
find SORTED_DATA/dog -type f | wc -l
```

Both counts should be 10. The page's legacy rename involving `small_cat_dog_dataset.zip?raw=true` does not match the current URL; `curl -o` avoids that filename problem.

**Alternative.** `find DATA -type f -iname 'cat*' -exec mv ...` handles nested directories and case variations, but is unnecessary for this flat, known dataset.

## Challenge 5: Automate the whole process

**Goal.** One `my_ultimate_script.sh` must create the Challenge 3 tree, download/unzip the Challenge 4 data, and place images under `data/raw/cat` and `data/raw/dog`; repeated execution should be predictable.

Use Challenge 3's `mkdir -p` and `touch` block, followed by:

```bash
archive=small_cat_dog.zip
url=https://raw.githubusercontent.com/TomHuynhSG/public_datasets/master/small_cat_dog_dataset.zip
curl -fL -o "$archive" "$url"
rm -rf DATA
unzip -q -o "$archive"
find DATA -type f -iname 'cat*' -exec mv -t data/raw/cat {} +
find DATA -type f -iname 'dog*' -exec mv -t data/raw/dog {} +
rm -rf DATA
rm -f "$archive"
```

Start the script with `#!/bin/bash` and `set -e`. Run it twice, then verify both image counts remain 10. Cleanup plus `mkdir -p` makes reruns deterministic; plain `unzip` may prompt and already-moved source files may disappear.

**Alternative.** Caching the archive saves bandwidth but may retain stale/corrupt data. Production automation should cache by checksum or immutable version rather than merely “file exists.”

## Challenge 6: File permissions and ownership

**Goal.** Create `~/filename.txt`, inspect and alter symbolic/octal modes, change owner/group, and decide whether `755` is suitable.

```bash
cd ~
echo 'This is a sample text for filename.txt' > filename.txt
ls -l filename.txt
chmod u+x filename.txt
chmod g-w filename.txt
chmod a+rx filename.txt
chmod 755 filename.txt
sudo chown root filename.txt
sudo chgrp root filename.txt
sudo chown "$USER:$(id -gn)" filename.txt
```

The page says “give read and execute permissions to everyone” but shows `chmod a+wx`, which adds **write**, not read. `a+rx` matches the prose. Mode `755` is normally wrong for a text/config file because it marks it executable; `644` or `640` is typical.

**Alternative.** POSIX ACLs provide per-user access beyond one owner/group/other tuple, but mode bits are the intended foundation and remain sufficient here.

### Mini challenge: Secure the deployment server

**Goal.** Build the required tree and assign exact least-privilege modes.

```bash
mkdir -p deployment_lab/{scripts,config,logs,secrets}
echo '#!/bin/bash' > deployment_lab/scripts/deploy.sh
echo 'environment=production' > deployment_lab/config/app.conf
echo 'Application started' > deployment_lab/logs/app.log
echo 'username=example' > deployment_lab/secrets/credentials.txt
chmod 750 deployment_lab/scripts/deploy.sh
chmod 640 deployment_lab/config/app.conf
chmod 644 deployment_lab/logs/app.log
chmod 600 deployment_lab/secrets/credentials.txt
chmod 700 deployment_lab/secrets
chgrp -R "$(id -gn)" deployment_lab
stat -c '%A %a %U:%G %n' deployment_lab/{scripts/deploy.sh,config/app.conf,logs/app.log,secrets,secrets/credentials.txt}
```

Expected modes are 750, 640, 644, 700, and 600 respectively. Directories need execute/search permission to enter them. Secrets must not be group/world-readable or executable.

**Alternative.** A secrets manager is better than a local credential file in production, but this exercise specifically teaches Unix access control.

## Challenge 7: Linux packages and terminal tools

**Goal.** Install/use `sl`, `cowsay`, `hollywood`, and `tree`, then understand tree depth and directory-only views.

```bash
sudo apt update
sudo apt install sl cowsay hollywood tree -y
sl
cowsay 'I Love DevOps at RMIT'
hollywood                    # stop with Ctrl+C
tree
tree -d
tree -L 2
```

Fedora uses `dnf`; `hollywood` may not be in its standard repositories.

**Alternative.** Containerizing novelty tools avoids changing a host, but package installation and command discovery are the learning goals.

### Mini challenge: Build your system administrator toolkit

**Goal.** Install and safely test `tree htop ncdu curl wget jq rsync tmux traceroute dnsutils lsof net-tools`. For every package, identify its main command, consult `--help` or `man`, run one safe example, and record its purpose, useful option, DevOps value, and realistic use.

```bash
sudo apt install tree htop ncdu curl wget jq rsync tmux traceroute dnsutils lsof net-tools
tree -L 2
htop                         # interactive; quit with q
ncdu ~
curl -I https://example.com
wget --spider https://example.com
printf '{"ok":true}\n' | jq .
rsync -avn source/ destination/
tmux new -s lab
traceroute example.com
dig example.com
sudo lsof -i :22
netstat -tulpn
```

Fedora calls `dnsutils` `bind-utils`. `ncdu` investigates disk usage, `jq` JSON, `tmux` persistent sessions, `lsof` file/port owners, and `rsync` efficient synchronization.

**Alternative.** `ss` and `ip` are modern replacements for much of `netstat` and `ifconfig`; the legacy tools remain useful when following old runbooks.

## Challenge 8: Log-file forensic analysis

**Goal.** Download `access.log`; count requests, 404s, and 5xx errors; identify top IPs/pages; generate `report.txt` from an executable script.

```bash
mkdir -p ~/log_analysis && cd ~/log_analysis
curl -O https://raw.githubusercontent.com/TomHuynhSG/public_datasets/refs/heads/master/access.log
awk 'END {print NR}' access.log
head -5 access.log
tail -5 access.log
grep '" 404 ' access.log > 404_errors.log
awk 'END {print NR}' 404_errors.log
grep -E '" 5[0-9]{2} ' access.log | wc -l
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -5
awk '{print $7}' access.log | sort | uniq -c | sort -nr | head -10
```

`analyze_logs.sh`:

```bash
#!/bin/bash
set -e
rm -f report.txt
{
  echo 'RMIT Web Solutions Log Analysis'
  echo "Generated: $(date)"
  echo '--- Server Error Summary ---'
  grep -E '" 5[0-9]{2} ' access.log | wc -l
  echo '--- Top 5 Client IPs ---'
  awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -5
  echo '--- Top 10 Requested Pages ---'
  awk '{print $7}' access.log | sort | uniq -c | sort -nr | head -10
} > report.txt
echo 'Log analysis complete. Report generated at report.txt'
```

Run `chmod u+x analyze_logs.sh && ./analyze_logs.sh`. At review time the log contained 42 records, five 404s, and four 5xx responses. `wc -l` reports 41 because the final record lacks a newline; `awk` counts records correctly. Field 7 assumes Common/Combined Log Format.

**Alternative.** GoAccess, Loki, ELK, Splunk, or CloudWatch scale and query logs better, but bypass the shell-pipeline lesson.

## Challenge 9: Bash detective crime

**Goal.** Use command-line tools, not an editor, to follow crime-scene, witness, vehicle, and membership evidence and identify the murderer.

```bash
curl -L -O https://github.com/TomHuynhSG/clmystery/archive/master.zip
unzip master.zip
cd clmystery-master
cat instructions
cd mystery
grep 'CLUE' crimescene
grep 'Annabel' people
```

The clues establish a male at least six feet tall, a blue Honda with plate beginning `L337` and ending `9`, and membership in AAA, Delta SkyMiles, Terminal City Library, and Museum of Bash History. Interview the Annabel candidates using their address/street records, then inspect vehicles and memberships:

```bash
grep -A5 'License Plate L337' vehicles
cat memberships/{AAA,Delta_SkyMiles,Terminal_City_Library,Museum_of_Bash_History} |
  grep -E 'Joe Germuska|Jeremy Bowers' | sort | uniq -c
```

Jeremy Bowers appears in all four membership files; Joe Germuska only twice. **Answer: Jeremy Bowers.**

**Alternative.** A database join or Python parser could solve it reliably at scale, but the mystery intentionally tests `grep`, `cat`, `head`, `tail`, sorting, and evidence narrowing.
