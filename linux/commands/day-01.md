=========================================
   LINUX DAY 01 - COMMANDS CHEAT SHEET
=========================================

--- 1. SYSTEM & NAVIGATION ---
whoami              -> Current logged-in user ka naam batata hai
pwd                 -> Current folder ka full path dikhata hai (Print Working Directory)
ls                  -> Current folder ki files aur folders list karta hai
ls -la              -> Hidden files (. se shuru hone wali) aur full details dikhata hai
cd <folder>         -> Kisi folder ke andar jane ke liye
cd ..               -> Ek step peeche (parent folder) aane ke liye
cd ~                -> Seedha Home directory mein jane ke liye
cd -                -> Pichle folder par wapas jump karne ke liye
clear               -> Terminal screen saaf karne ke liye

--- 2. FILES & FOLDERS BANANA ---
mkdir <name>        -> Naya folder (directory) banane ke liye
mkdir -p a/b/c      -> Ek saath nested folders banane ke liye
touch <file>        -> Khali (empty) file banane ke liye

--- 3. GIT & GITHUB WORKFLOW ---
git --version       -> Git installed hai ya nahi check karne ke liye
git clone <url>     -> GitHub repo ko Linux mein download karne ke liye
git add <file>      -> File ko commit ke liye stage (ready) karne ke liye
git add .           -> Saari modified files ko ek saath stage karne ke liye
git commit -m "msg" -> Changes ko message ke saath save karne ke liye
git push            -> Local commits ko GitHub par upload karne ke liye

--- 4. TERMINAL SHORTCUTS ---
Tab                 -> File ya folder ka naam auto-complete karta hai
Up / Down Arrow     -> Purane chalaye hue commands wapas lane ke liye
Ctrl + L            -> Screen clear karne ka fast shortcut