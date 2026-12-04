### **1. Intro to VCS**
#### ==🟢**ايه هو الVCS:**==
- هو اختصار لVersion Control System وده software (بدأ في السبعينيات) بيtrack التعديلات اللي بعملها في أي فايل أنا بشتغل عليه وبيsave الفايل/ات بالتعديلات الجديدة في مكان خاص أقدر ارجع له واشوف انا عدلت المحتوى بتاع الفايل الأصلي كام مرة وأيه التعديل اللي تم.
- ومن فكرته أسس **لينوس تورفالدز** الGit عشان يشارك عليه الsoftware الجديد بتاعه **Linux** والناس تقدر تشوف linux وتشارك في تطوير الSource Code بتاعه، وده بعدما شركة **BitKeepers** (من الشركات اللي كانت بتوفر الVCS) خلت في رسوم على الusers اللي عاوزين يشوفوا linux من الVCS (يعني هتدفع فلوس عشان تشوف حاجة مجانية أصلا 🤷‍♂️).
---
### **2. History of Git**
#### ==🟢-> أنواعه:==
**1- الLocal VCS:** عمليات الsoftware انا اللي بعملها بنفسي وأنا بس اللي اقدر اطَّلع على الversions اللي بتتعمل من الفايل الأصلي.

**2- الCentral VCS:** البيئة بتاعته بتبقى online ومكونة من:
		1- الCentral Server: فيه الفايل الأصلي والشغل بيتم جواه(يعني لو الاتصال فصل الشغل هيقف).
		2- الComputers: اللي بيشتغل من خلالها الusers (النظام ده كان موجود في الشركات أكتر).

**3- الDistributed VCS:** شبه الcentral في أني بوصل للفايل من server معين ولكن بقدر أclone نسخة من الفايل وانزلها على جهازي (قلت يclone مش يdownload لأن النسخة المُحمَّلة بتفضل متصلة بالفايل الأصلي بحيث لو حصله أي تعديل انا بقدر اعرفه علطول) ولما النسخة بتنزل بتعامل كLocal بقى. ^1b2a36
- وكمان اقدر استخدم النسخ الموجودة على أي جهاز موجود معايا على الserver ده.
- الGit بقى هو Distributed وبيبقى Local لما بنزل الفايل عندي وابدأ اشتغل.
---
#### ==🟢->  أزاي الVCS بيtrack التعديلات:**==
1. أول طريقة (الIncremental Differences) أنه يsave كل تعديل لوحده يعني النسخة الجديدة هيبقى فيها التعديل بس لكن محتوى الفايل نفسه موجودة في الفايل الأصلي بس.
2. تاني طريقة أنه بيsave الفايل كله بعد أي تعديل يتم عليه يعني النسخة الجديدة هيبقى فيها المحتوى الأساسي+التعديل، والGit بيستخدم الطريقة دي.
---
### **3. Git Architecture**
- تكوين أي  الArchitecture في العموم يتم بناءاً على الRequirements بتاعة الSituation اللي انا فيها، وبتنقسم لنوعين: الNon-functional والFunctional.
- الArchitecture بتاع VCSs كان عبارة عن Working Directory (اللي بعمل فيه التعديلات) و Git Repository (النسخ بتتحفظ فيه) اسمه ال(2Tree Architecture)
- الRequirements في الGit كانت:
###### **1- Track Everything:**
- عاوز النظام يراقب كل حاجة وكل تغيير فا حتى تغيير أسماء الفايلات مثلا محتاج يتراقب وبالتالي انا محتاج اعمل شبه تعريف تاني للfile أو الfolder اقدر اميزهم به، فأصبح الFile = Blob والFolder = Tree (الفرق أن كده النظام هيتتبع الcontent والmeta data بتاعتهم)
###### **2- OS Independent:** يعني يشتغل على أي نظام تشغيل 
- هخلي التصميم بتاعه بسيط ومفيهوش أي حاجة معقدة زي الdatabases مثلا وبالنسبة للWD والRepo فا هخلي الRepo عبارة عن Tree جوا الWD وهيبقى اسمه (git repo.) 
###### **3- Unique ID:** for any object
- هعمل identifier لكل object عن طريق hash function زي:
  1- الMD-5
  2- الSHA-1 (Secure Hash Algorithm) ودي بتطلع 160 bits يعني 40 characters
  - الcommand اللي بيعمل هاش: `git hash-object --stdin` أو `shasum`
    ==🟢**ملحوظة:**== الshasum بتزود الtype, size and null قبل الحاجة اللي هتhashها وده بيفرق في النتيجة.
###### **4- Track History:** كل تفاصيل التعديل اللي بيتم
- طب أزاي؟؟ قالك يبرنس عن طريق مقارنة الSHA-1 اللي أنت لسه عاملها لكل blob فا لو ظهر اختلاف بينهم يبقى أكيد حصل تعديل على الblob ده وهيتم تتبعه بالكامل.
###### **5- No Content Change**

 - ال==🟢Git Architecture== هو 3Tree Architecture عبارة عن الWD والRepo وبينهم الStaging Area (index) وهو يعتبر فايل عادي وأهميته أني بعمل فيه شبه حفظ مبدئي للversion عشان لو احتجت ارجع اعدل تاني في نفس المرة بدل ما اعمل commit وارجع فيه تاني.
---
### **4. Git File States**
- ==🟢**حالات الفايل:**== بعرفها ب `git status` وده في الWD طبعاً.
  1- **ال(U)Untracked:** لما الفايل بيبقى لسه في الWD.
  2- **الTracked:** لما بعمل staging للفايل بالcommand (``git add``) ولكن بيبقى مش معمول له version في الrepo لسه، الversion بتتعمل بالcommand (``git commit``).
  3- **ال(M)Modified:** ده Tracked File وcommited بس اتعمل عليه تعديل في الWD وبالتالي الSHA-1 بتاعته اتغيرت.
  4- **الUnmodified:** ده Tracked File وcommited من Git ولكن لم يتم التغيير فيه من آخر Commit يعني يتم تتبعه من git ومعتمد من git ولكن محتواه لم يتم تغييره.

---
### **5. Install & Initialize Git**
- Introduce yourself to **Git**:  عشان أي تعديل هيتعمله هيتكتب فيه بيانات اللي عمله
```
1- git config --global user.name "your username"
2- git config --global user.email "your email"
```
- global -> .يعني أي مشروع هيتعمل هيتسجل بالاسم والايميل ده إذا متمش تعديلهم
```
3- git config --list
```
- --list -> .دي بتعرض البيانات المسجلة
- --system -> .هيستخدم البيانات دي على كل المستخدمين بالمشاريع بتاعتهم
```
4- mkdir dirname
```
- To create a new directory.
```
5- cd dirname/
```
- To change the current directory.
```
6- ls -al
```
- It shows all files in the directory and their metadata.
```
7- echo "Hello World" >> file.txt
-> git status
-> git add file.txt
-> git commit -m "Add file.txt"
```
- Creating a text file, showing its status, adding to **Index** and then committing.
```
8- git init
```
- To initialize the ==current directory== and its files as a git repository with blobs and trees(they will be Untracked at the beginning).

---
### **6. Explore Git Objects & Trees**
```
1- git ls-files (-s to show the SHA-1 for all files)
```
- To Explore all files in the Index(Staging Area).
```
2- find .git/objects/ -type f (for files)
```
- To show all files in the .git repo.
- نتيجة الأمر ده بتبقى Path الفايل وأخره الSHA-1 بتاعته كأنها اسمه، مثال؟
- .git/objects/==b7==/==b7==aec520dec0a7516c18eb4c68b64ae1eb9b5a5e 
- الtrick هنا أن الSHA-1 (اللي هي اسم الفايل دلوقتي) متخزن في tree اسمها بقى هو أول 2chars في الSHA-1 وده للتنظيم مش أكتر.
```
3- git cat-file -t (The file's SHA-1)
```
- To check the type of object.
```
4- git cat-file -s (The file's SHA-1) 
```
- To check the size of object.
```
5- git cat-file -p (The file's SHA-1)
```
- To check the content of object.
- يبقى انا كده عملت فايل وحطيته جوا فولدر وبعدها حولتهم لgit repo وعملت لهم Staging كمان يبقى كده فاض ايه؟؟ بالظبط أني ابدأ اعمل أول version ليا من الفايل وده ب...
```
6- git commit -m "An explanatory message" (-m is for message)
7- git config --global core.editor "vim مثلاً"
   git commit
```
- الcommand ده بيدي حرية أكتر في كتابة الmessage بتاعة الcommit.

- لو رجعت اشوف محتوى الgit repo. بعد الcommit هلاقي أن الفايل اتعمله أكتر من version...طب أزاي؟ قالك أن الفايل ده له حالة لواحده بيتعملها تتبع والفولدر اللي الفايل جواه نفس الكلام والفايل والفولدر لهما حالة برضه بيتم تتبعها وبالتالي الversions الجديدة بتبقى 3 لكل commit ومتعرفش تفرق الفايل من الفولدر...طب هو مش كده يعتبر لغبطة للuser؟ ما هو عمك بقى عمل object تالت غير BlobوTree اسمه **Commit** وده مجرد توصيف بيقولك الbatsh أو اللcommit اللي اتعملت كان فيها كام blob وكام tree واتعملت أمتى ومين عاملها.
```
8- git logs
```  
- To show your git activities history.

---
### **7. Basic Git Operations**
- لما بعمل commit لتاني version بتبدأ تشاور على الparent بتاعها واللي هو في الحالة دي هو **الRoot Commit** ولكن في الطبيعي أن الparent هو الversion اللي قبل آخر committed version والخط اللي بيتكون ده كله اسمه **Branch** يعني فرع زمني وgit بيسميه **Master**.

- في حاجة اسمها Head ودي مهمتها أنها تشاور على (هي pointer يعني) النسخة الزمنية (من عدد معين من النسخ) اللي أنا هستخدمها في الWD ولو أنا محددتهوش بيبستخدم آخر نسخة كـdefault. 
```
1- git diff
```
- Shows all version differences (if exist) between the WD, the Index and the git repo.
```
2- gir diff --stagging
```
- Shows all version differences (if exist) between the Index and the git repo.
```
3- git show file.name(maybe its SHA-1)
```
- ده بيعرض تفاصيل الobject بداية من الcommit لحد محتوى الفايلات اللي جواه نفسها.
```
4- git diff filename1..filename2 
```
- بيقارن بين 2 objects. 

---
### **8. Undoing Things**
- أي تعديل بيتم سواء اضافة أو حذف git بيعتبره اضاقة ليه؟؟ لأن فعلياً git مش بيمسح حاجة هو بس بيقولك أن فايل كذا ده أنت مسحته لكن لو عاوز تمسحه فعلا بتعمل كده من الOS نفسه أو...
```
1- rm -rf .filename/
```
- طب لو أن عملت staging لـfile بالغلط وعاوز ارجعه تاني من Tracked لـUntracked؟؟
```
2- git rm --cached filename
```
- لو شغال على فايل في الWD واحتجت ارجع لآخر نسخة له في الIndex؟؟
```
3- git restore filename  (from modified to unmodified)
```
- كنا اتكلمنا عن الHead من شوية...قالك لو أنت عاوز تغيير الversion اللي هي بتشاور عليه بـ
```
4- git reset HEAD~عدد الخطوات اللي هرجعها
5- git reset --hard HEAD~عدد الخطوات اللي هرجعها
```
- الأولى بتغير الversion بس في الStaging Area فقط (وده الصح عشان لو في غلطة متسمعش علطول في الWD)
  - التانية بتغير الversion وبتسمع في الWD مباشرة.
```
6- git reflog
7- gti reset HEAD@{}
```
- الreflog بيعرض الhistory بتاعة الhead وباقي الversions.
- لو عاوز ارجع الHead زي ما كان تاني.

---
### **9. Tags**
- مش شرط كل تعديل اعملّه commit اعتبره version جديدة يعني ممكن يبقى تصليح لحاجة معينة وبس، لكن أكيد في تعديل معين هعملّه commit وهيكون version مهم بالنسبة لي وهحتاج أني اعلّمه وسط باقي الcommits...وده هيتم باستخدام ال**Tag Object** وأهميته في تسهيل الانتقال بين النسخ المهمة.
- الTag نوعين: 
	1- الLightweight: مجرد pointer لـspecific commit.
	2- الAnnotated: بيتم تخزين الtaged version كـfull objects في الgit db.
Annotated:```
1- git tag -a <verison> -m "<msg>"
2- git show <version>```

---
### **10. Git Branching**
- من اسمه كده انا في الطبيعي عندي الLinear branch أو الTimeline الأساسي وفيه الHead بيشاور على الmaster والmaster بيشاور على آخر نسخة واللي بيبقى الWD شغال بيها بشكل ده...![[Pasted image 20261007092303.png|544]]
- ممكن ابقى عاوز اعمل نسخة ==متفرعة==(يعني هعمل branch جديد) من الmaster واجرب عليها شوية حاجات.![[Pasted image 20261007094852.png]]
```
1- git branch <branchname>
2- git branch
```
- وعشان ابدّل الbranch اللي انا فيه بأي واحد تاني...```<git switch <branchname``` وطبعاً لو انا عامل تعديل في branch B وبعدها نقلت لـbranch A التعديل ده هيتشال لأن الbranches في الطبيعي ==منفصلة== والتعديل اللي بيتعمل في B مش بيسمّع في A.

---
### **11. Merging Branches**
- ممكن ادمج اتنين branches مع بعض عن طريقي انا بقف في branch A اللي هعمل فيه الدمج مع branch B...
```
1- git switch <A>
2- git merge <B>
3- git branch  -> To see the current branch after merging.

4- git branch --merged  -> Shows the current branch and his merged branches.
5- git branch -d <branchname>  -> Deletes a branch
```
- لحد هنا بتبقى حالة الmerge بسيطة لأن بيبقى في تفريع واحد طالع فا بدمجه وخلاص، طب لو كان في تفريعين من الbranch A واحد لbranch B والتاني اتعمل من A والmaster بيشاور عليه؟؟![[Pasted image 20261007102212.png]]

- في الحالة دي git بيستخدم الThree-Way Merge وده باختصار..
	أن git بيجيب آخر فايل مشترك بين الbranchين(الbase file) وبيضيف عليه تعديلات الbranch A وتعديلات الbranch B وبيعملّه commit(ده طبعا لو محصلش merge conflict) وبكده يبقى دمج الbranchين ✅
  ![[Pasted image 20261007102548.png]] 
- في command اسمه **rebase** وده هو هو الmerge ولكن الفرق أن لما بيعمل دمج بيرجع الbranch في خط واحد كأن محصلش حاجة. 

---
### **12. Working With Remotes**

- اتكلمنا على جزئية أن عندي server بclone a version من الrepo بتاعه(هو كان يعني ايه clone؟؟ طب ما تاخد تكلمه أنت..[[Git & GitHub#^1b2a36]]) وبشتغل عليها وبعمل Push للفايل ده(أو Pull للupdates) على الserver repo تاني (وكده يبقى اسمه Remote Repo لأنه غير الLocal Repo اللي في المشروع) ، طب أنا بقدر اعمل  Push أو Pull أصلا فين؟
	1- ممكن في Repo تبع أي Server خاص.
	2- ممكن في فولدر تاني على نفس جهازك(تقدر تعمل Repo عادية داخل فولدر آخر وتربطها بمشروعك، أو تستخدم Bare Repo كمكان مركزي لتبادل الـ Commits).
	3- والأشهر هو استخدام GitHub أو GitLab.
- لكن لو عندك Repo واحدة بس، ومفيش Remote متوصّل بيها، فمش عندك وجهة يرسل إليها `push` أو مصدر يجلب منه `pull`.
**->==🟢Note:==**
	- ال`commit` = تسجيل التغييرات في الـ Local Repo.
	- ال`push` = إرسال الـ Commits إلى Remote Repo.
	- ال`pull` = جلب التغييرات من Remote Repo ودمجها محليًا.
	- ال`fetch` = جلب التغييرات من Remote Repo بدون دمجها.
- طب أزاي بعمل Remote Repo؟؟ يُفضل أعمل split للterminal واحد لأوامر الremote وواحد للlocal...
```
In Remote Repo Terminal:
         ex: remote-repo
1- mkdir <remote.repo.name>
2- cd remote-repo/
3- echo "Text" >> file1.txt (يعني احط أي فايل عشان الخطوة الجاية)
4- git init
---
In Local Repo Terminal:     ex: local-repo
1- git clone ./remote-repo/ <local.repo.name> (لو محددتش اسم هيتحفظ باسم الريموت)
2- cd local-repo/
وبكده بقى عندي الاتنين ريبوز واقدر استخدمهما بعد كده
3- git remote
output => origin -> يعني الريبو اللي واقف فيه ده متاخد من ريموت ريبو

4- git remote -v
output => remote-repo url + العمليات اللي ممكن اطبقها عليه
	ex: 
		origin  https://github.com/USERNAME/my-project.git (fetch)
		origin  https://github.com/USERNAME/my-project.git (push)
```
- لو عاوز اعرف عندي كام branch في الremote repo..بـ`git branch -r`
- لو عاوز اربط الـ Local Repo الموجودة على جهازي بـ Remote Repo تانية، زي الRepo على GitHub مثلا......`<git remote add <shortname> <url`
- بجيب الupdates اللي حصلت في الremote repo؟...`<git fetch <remote.name` ونفس الكلام مع push و pull.

- أي branch انا بعمله(يعني مكنش موجود قبل كده) غير الmaster بحتاج أني اعمله upstream branch في الremote عشان اقدر اعمل `push` عليه وميحصلش error (الlocal branch عشان اعمله `push` لازم يبقى في **Tracking Branch** مقابل له في الremote يعمل معاه Synchronization )
- طبعاً حل المشكلة دي في سطر واحد وهو أني هعمل الTracking Branch في الRemote وهرفع عليه في نفس الخطوة(بنفذه لمرة واحدة لأن الbranch ده جديد، ولما بضيفه خلاص هرفع عليه بعد كده عطلول)...
```
git push -u <remote.name> <tracking.branch.name>
```


---
### **13. Git in VS Code**
- الsection كله شغل Practical فا المشاهدة مع التطبيق أفيد.

---
### **14. Intro to GitHub**
- الGitHub هو Hosting Service for git repos بحيث أقدر ارفع عليه repos أو أaccess الrepos الموجودة عليه، وهو بيساعد Git أنه يبقى Distributed VCS.
- 1- عملت أكونت وعاوز اعمل Repo بقى، بختار new من الprofile... 
![[Screenshot 2026-10-11 101513.png]]
- 2- لازم اسم الريبو يكون unique، والREADME file(أهمهم) ده بيبقى ملخص للRepo وكده.
![[Pasted image 20261011101717.png]]

---
### **15. basic GitHub Repo Operations**
-  طبَّق مع الفيديو برضه أحسن.😁![[WhatsApp Image 2026-10-11 at 10.45.11 AM.jpeg]]
---
### **16. basic GitHub Workflow**
الـ Basic GitHub Workflow هو الخطوات الأساسية اللي بتتبعها عشان تشتغل على مشروع باستخدام Git وGitHub، سواء لوحدك أو مع تيم.

#### **خطواته:**
1. Create / Clone Repository
- بتنشئ مشروع جديد أو تنزّل مشروع موجود من GitHub.
```
git clone <REPO.URL>
```

2. Make Changes
- تعدّل الملفات أو تضيف ملفات جديدة في VS Code.

3. Stage Changes
- تختار التغييرات اللي عايز تسجلها.
```
git add .
```

4. Commit
- تسجل التغييرات في تاريخ المشروع.
```
git commit -m "Add login page"
```

5. Push
- ترفع الـ Commits إلى GitHub.
```
git push
```

### **لو بتشتغل مع تيم؟**
غالبًا هتعمل الخطوات دي قبل ما تبدأ شغلك:
```
git pull
git switch -c feature-login
```
- الأول تجيب آخر التحديثات، والتاني ينشئ فرع جديد للشغل على ميزة تسجيل الدخول.

بعد ما تخلص:
```
git add .
git commit -m "Add login feature"
git push -u origin feature-login
```
بعدها بتفتح Pull Request (PR) على GitHub عشان أعضاء التيم يراجعوا التغييرات، وبعد الموافقة يتم دمجها في الفرع الأساسي.
### ده الـWorkflow
```
Clone / Pull
     ↓
Make Changes
     ↓
git add
     ↓
git commit
     ↓
git push
     ↓
Pull Request → Review → Merge
```
الفرق المهم: `commit` بيسجل التغييرات محليًا، لكن `push` بيرفعها إلى GitHub، والـ Pull Request وسيلة لمراجعة ودمج شغلك مع شغل التيم.

---
### **17. Authenticating to Push to GitHub**
### **1. ليه محتاج Authentication؟**
لما تكتب:
```
git push origin main
```
- الGitHub محتاج يتأكد من هويتك، وإن عندك صلاحية ترفع التغييرات...فيه طريقتين أساسيتين للمصادقة:
1. **HTTPS + Personal Access Token (PAT)**
- بتستخدم رابط HTTPS، وبتصادق باستخدام Token بدل كلمة مرور حساب GitHub.

1. **SSH Key**
- بتنشئ مفتاحين، واحد عام (Public) بتضيفه لحساب GitHub، وواحد خاص (Private) بيفضل على جهازك.

### **2. الطريقة الأولى: HTTPS**
لو رابط الـ Remote عندك بالشكل ده:
```
https://github.com/USERNAME/REPO.git
```
فأنت بتستخدم HTTPS.

- لو Git طلب منك بيانات تسجيل الدخول، كلمة مرور حساب GitHub العادية مش هتشتغل للمصادقة على عمليات Git عبر HTTPS. بدلًا منها، تقدر تستخدم Personal Access Token.
==الخطوات:==
1. تدخل إعدادات GitHub وتفتح Developer settings.
2. تختار Personal access tokens.
3. تنشئ Token بصلاحيات مناسبة للـ Repository.
4. لما Git يطلب بيانات المصادقة، تستخدم اسم المستخدم والـ Token بدل كلمة المرور.

### **3. الطريقة الثانية: SSH**
- دي طريقة شائعة ومريحة لو هتستخدم Git باستمرار.
#### الخطوة الأولى: إنشاء SSH Key
- على Windows، افتح Terminal في VS Code واكتب:
```
ssh-keygen -t ed25519 -C "your_email@example.com"
```
اضغط Enter لاستخدام المسار الافتراضي، وحدد Passphrase لو حابب تضيف حماية للمفتاح الخاص.
#### الخطوة الثانية: عرض الـ Public Key
- لو بتستخدم PowerShell:
```
Get-Content ~/.ssh/id_ed25519.pub
```
انسخ الناتج، وبعدها افتح GitHub:
- Settings → SSH and GPG keys → New SSH key
==مهم:== انسخ الملف اللي آخره `.pub` فقط. ما تشاركش ملف `id_ed25519` لأنه المفتاح الخاص.
#### الخطوة الثالثة: اختبار الاتصال
```
ssh -T git@github.com
```
#### الخطوة الرابعة: استخدام SSH للـ Remote
- لو الـ Remote عندك HTTPS، تقدر تغيّره إلى SSH:
```
git remote set-url origin git@github.com:USERNAME/REPO.git
```
وبعدها:
```
git push origin main
```
هيستخدم SSH للمصادقة، بشرط إن المفتاح متضاف صح وإن عندك صلاحية الكتابة على الـ Repository.

---
### **18. Forking GitHub Repos**
- هو إنشاء نسخة من Repository موجودة على GitHub تحت حسابك أنت.
#### **1. الفرق بين Fork و Clone**
1. **Fork**
- بيعمل نسخة من الـ Repository على حسابك في GitHub، بحيث تقدر تعدّل فيها وتعمل Push من غير ما تحتاج صلاحية الكتابة في المشروع الأصلي.
2. **Clone**
- بينزّل نسخة من الـ Repository على جهازك عشان تشتغل عليها محليًا.

- يعني ممكن تعمل Fork الأول على GitHub، وبعدها Clone للنسخة اللي بقت موجودة على حسابك.
#### **2. إزاي تعمل Fork لمشروع؟**
- خلينا نفترض إن فيه مشروع أصلي اسمه `awesome-project` على حساب شخص تاني.
الخطوات:
1. افتح الـ Repository الأصلية على GitHub.
2. اضغط Fork.
3. اختار حسابك واضغط Create fork.
4. افتح نسختك الجديدة واضغط Code، وانسخ رابط HTTPS.
5. افتح Terminal واكتب:
```
git clone https://github.com/YOUR_USERNAME/awesome-project.git
cd awesome-project
```
كده بقي عندك نسخة محلية تقدر تعدّل فيها.
#### **3. إزاي تساهم في المشروع الأصلي؟**
- بعد ما تعدّل الكود، هتحتاج ترفع التغييرات على الـ Fork بتاعتك، وبعدين تطلب دمجها في المشروع الأصلي.
```
git switch -c fix-bug
```
بعد ما تعمل التعديلات:
```
git add .
git commit -m "Fix bug"
git push -u origin fix-bug
```
- بعد كده افتح GitHub واعمل Pull Request (PR) من الفرع `fix-bug` في الـ Fork بتاعتك إلى الفرع المناسب في الـ Repository الأصلية.
- صاحب المشروع يراجع التغييرات ويقرر إذا كان هيقبلها ويدمجها أم لا.
#### **4. طيب إيه الفرق بين `origin` و`upstream` هنا؟**
دي نقطة مهمة جدًا في الـ Fork Workflow.
- ال`origin`: غالبًا الـ Fork الموجودة على حسابك.
- ال`upstream`: الـ Repository الأصلية لصاحب المشروع.
ممكن تضيف المشروع الأصلي كـ `upstream` كده:
```
git remote add upstream https://github.com/ORIGINAL_OWNER/awesome-project.git
```
وتتأكد من الروابط:
```
git remote -v
```
هيكون عندك تقريبًا:
```
origin    https://github.com/YOUR_USERNAME/awesome-project.git
upstream  https://github.com/ORIGINAL_OWNER/awesome-project.git
```
لو المشروع الأصلي اتحدّث وعايز تجيب آخر تغييراته:
```
git fetch upstream
git switch main
git merge upstream/main
```
وبعدها تقدر تحدّث الـ Fork على GitHub:
```
git push origin main
```
لاحظ إن الخطوات دي بتفترض إن الفرع المحلي اسمه `main` وإن مفيش تغييرات محلية متعارضة أو غير محفوظة.

---