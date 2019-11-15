# Overview 

The main octopus-collector is to collect raw data (metrics, code smells, agglomerations, and refactorings) from Java projects stored in git repositories. If you give a list of Java git repositories, octopus-collector will iterate over the project's git log, checkout each commit, and, for each one, collect the raw data. Each type of raw data is isolated in a single file as shown below:

* **agglomerations.json**: List of code smell agglomerations found for a particular version of a given software project;
* **metrics.csv**: All metrics collected with the Understand project;
* **refactorings.json**: All refactorings of a given pair of commits collected with RefMiner;
* **smells.json**: All code smells detected by Organic.

For a given Java git repository (java_repo), the output of octopus-collector is another git repository named **results_repo**. We chose to use git as the output because we can leverage the compression and versioning of git, making the output space-efficient, but a bit harder to read. 

# Structure of results_repo 

The results_repo contains all raw data of a single java_repo. There is a one-to-one mapping between them. For each commit of java_repo, a corresponding commit exists in results_repo. Let's assume that java_repo contains 3 commits: _a_, _b_, and _c_. After the job of octopus-collector, a results_repo would be generated with also 3 commits: _x_, _y_, and _z_. The commit _x_ of results_repo would contain all raw data from the commit _a_ of the java_repo. Similarly, _y_ would contain the data from _b_, and _z_ from _c_. 

If java_repo has thousands of commits, results_repo would also have thousands of commits by following the same rule: 1 commit of results_repo corresponds to the raw data of 1 commit of java_repo. In order to discover the link between the commits, we added some metadata in results_repo. **Each commit of results_repo contains a message that is, in fact, the commit hash of java_repo**. In this way, if you ```cd``` into the results_repo and run a ```git log``` you would have the following output:


```
> cd results_repo
> git log

commit z (HEAD -> master, origin/master, origin/HEAD)
Author: Someone <someone@gmail.com>
Date:   Tue May 15 14:50:06 2018 -0300

    c

commit y
Author: Someone <someone@gmail.com>
Date:   Tue May 15 14:49:47 2018 -0300

    b

commit x
Author: Someone <someone@gmail.com>
Date:   Tue May 15 14:49:23 2018 -0300

    a
```

Observe that the message of commit _z_ is _c_, indicating that the commit _z_ of results_repo contains the raw data of commit _c_ of java_repo. Similarly, the message of commit _y_ is _b_, and from _x_ is _a_.

# How to navigate in a results_repo?

Once the content of the last section is understood, the navigation is fair simple. You just need to run some git commands to checkout the commit you are interested in. In this section, we use a results_repo from the ```couchbase-java-client``` project. Let's assume we want to read the raw data of the commit ```92310940057153d55f3f8fb82b426e3771a51122``` from ```couchbase-java-client```. As we know, the corresponding results_repo will have one commit with the raw data, so let's go to it. 


```
> cd results_repo
> git log
commit 5ea1c76bc5286f9cbf301fa3f3fc0c7c13d8b4f6 (HEAD -> master, origin/master, origin/HEAD)
Author: Diego Cedrim <diego.cedrim@gmail.com>
Date:   Tue May 15 14:50:06 2018 -0300

    5f2ee87406cc488168ab2d878552df8d7797edbd

commit d535532995326dbfb3f4faa9a189f42a9b97e2cf
Author: Diego Cedrim <diego.cedrim@gmail.com>
Date:   Tue May 15 14:49:47 2018 -0300

    15c332a2f454d0046edb6c81c9ed2c0e14c91409

commit 2b8b189ba7d3ec51ca831df1e1b61ce3bd617782
Author: Diego Cedrim <diego.cedrim@gmail.com>
Date:   Tue May 15 14:49:23 2018 -0300

    446b68a5f3fdc92128fa30d586722bdde477f264

commit dcb2c7585e50d61ea5a1e3df9b66cc53a9641ee3
Author: Diego Cedrim <diego.cedrim@gmail.com>
Date:   Tue May 15 14:49:02 2018 -0300

    92310940057153d55f3f8fb82b426e3771a51122 <-- WE ARE INTERESTED IN THIS ONE!

commit 806a38fe82aa92f8a119d94b0679f594b2996914
Author: Diego Cedrim <diego.cedrim@gmail.com>
Date:   Tue May 15 14:48:41 2018 -0300

    4076dcbc4c22740aa31795893b2f356ab097d35a
```

By looking to the log, we know that the corresponding results_repo commit is dcb2c7585e50d61ea5a1e3df9b66cc53a9641ee3. To get the raw data, you just need to run the following command:

```
> git checkout dcb2c7585e50d61ea5a1e3df9b66cc53a9641ee3
```

After this, all files from the results_repo will change to the state of dcb2c7585e50d61ea5a1e3df9b66cc53a9641ee3. To be sure that you are in the commit you want, run this:

```
> cat state.txt

commit: 92310940057153d55f3f8fb82b426e3771a51122
```

The content of the state.txt file is the commit of the corresponding java_repo. Since it is 92310940057153d55f3f8fb82b426e3771a51122, then we know we are in the commit we want. 

# What if we have thousands of commits?

The instructions in the previous section are easy to understand, but not useful we he have thousands of commits, since we would have to spend a lot of time navigating the log. However, you can find the commit you want with only one command:

```
> git log --pretty="%H;%s" | grep --color <commit_from_java_repo> | cut -d ';' -f 1
<commit_from_results_repo>
```

For instance, let's see our previous example. To find the corresponding commit of 92310940057153d55f3f8fb82b426e3771a51122, just run:

```
> git log --pretty="%H;%s" | grep --color 92310940057153d55f3f8fb82b426e3771a51122 | cut -d ';' -f 1
dcb2c7585e50d61ea5a1e3df9b66cc53a9641ee3 <-- THIS IS THE COMMIT YOU WANT!
```

With this hash, just checkout and get the data :)