<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/CHILIM~1.TAI/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/CHILIM~1.TAI/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{color:#24292F;
	font-size:13.75pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	white-space:normal;}
.xl64
	{color:#24292F;
	font-size:8.0pt;
	font-family:Consolas, monospace;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl65
	{color:#24292F;
	font-size:10.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl66
	{border:.5pt solid windowtext;}
.xl67
	{color:#24292F;
	font-size:10.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#0070C0;
	mso-pattern:black none;
	white-space:normal;}
.xl68
	{background:yellow;
	mso-pattern:black none;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



Git   Commands |  
-- | --
Command | Description
git init | Initialize   a local Git repository
git clone ssh://git@github.com/[username]/[repository-name].git | Create   a local copy of a remote repository
Basic Snapshotting |  
Command | Description
git status | Check   status
git add [file-name.txt] | Add   a file to the staging area
git add -A | Add   all new and changed files to the staging area
git commit -m "[commit message]" | Commit   changes
git rm -r [file-name.txt] | Remove   a file (or folder)
Branching & Merging |  
Command | Description
git branch | List   branches (the asterisk denotes the current branch)
git branch -a | List   all branches (local and remote)
git branch [branch name] | Create   a new branch
git branch -d [branch name] | Delete   a branch
git push origin --delete [branch name] | Delete   a remote branch
git checkout -b [branch name] | Create   a new branch and switch to it
git checkout -b [branch name] origin/[branch name] | Clone   a remote branch and switch to it
git branch -m [old branch name] [new branch name] | Rename   a local branch
git checkout [branch name] | Switch   to a branch
git checkout - | Switch   to the branch last checked out
git checkout -- [file-name.txt] | Discard   changes to a file
git merge [branch name] | Merge   a branch into the active branch
git merge [source branch] [target branch] | Merge   a branch into a target branch
git stash | Stash   changes in a dirty working directory
git stash clear | Remove   all stashed entries
Sharing & Updating   Projects |  
Command | Description
git push origin [branch name] | Push   a branch to your remote repository
git push -u origin [branch name] | Push   changes to remote repository (and remember the branch)
git push | Push   changes to remote repository (remembered branch)
git push origin --delete [branch name] | Delete   a remote branch
git pull | Update   local repository to the newest commit
git pull origin [branch name] | Pull   changes from remote repository
git remote add origin   ssh://git@github.com/[username]/[repository-name].git | Add   a remote repository
git remote set-url origin   ssh://git@github.com/[username]/[repository-name].git | Set   a repository's origin branch to SSH
Inspection & Comparison |  
Command | Description
git log | View   changes
git log --summary | View   changes (detailed)
git log --oneline | View   changes (briefly)
git diff [source branch] [target branch] | Preview   changes before merging



</body>

</html>