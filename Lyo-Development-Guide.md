Lyo Development Guide

This document provides guidance to the Eclipse Lyo project leads on how to manage a Eclipse Lyo release. It  is largely based on the [Eclipse Project Handbook](https://www.eclipse.org/projects/handbook/) but also includes the project-specific actions that must be done in order to remain compliant with the handbook process.

NB! The steps 2 to 5 below only apply when a minor (eg 1.1.1 -> 1.2.0) or a major (eg 1.1.1 -> 2.0.0) version is released. When a bugfix release is made, the review does not have to be requested (but a release entry must be created anyway, see step 1).

Acronyms
========

-   IP: Intellectual Property
-   PMC: Project Management Committee aka "Chris Aniszczyk" :D
-   EMO: Eclipse Management Organization, aka emo@eclipse.org where Sharon or Wayne usually reply.

Release Checklist
=================

For a successful release, Eclipse Lyo project leads must:

1. Write a release roadmap and decide on the:
    -   version
    -   kind of the release (major, minor, service)
1. Create a new Lyo release entry.
1. Create a new branch in case of a service release.
1. Get the job done!
    - File all the necessary CQs ASAP.
    - make sure to mark every Bugzilla issue with the milestone that corresponds to the version of the upcoming release.
    - make sure to mark every Github issue under the "Eclipse Lyo" project.
1. Request a release review unless it is a service release.
1. Create an IP log.
1. Request an IP log review.
1. Request a PMC approval.
1. Pass the IP log review.
1. Pass the release review.
1. Deploy the artifacts approved for release.
    - Drop the SNAPSHOT qualifier from the repos and merge those patches in the right order: core goes first, then client & server and then the rest.
    - Use manual Hudson build configs to trigger the copying of the artifacts ready for the release to the stable update site (to "promote" those 'edge' builds to 'stable').
1. Tag the the release commit in every repo with the 'v#.#.#' label.
1. Update the eclipse.org/lyo homepage to point to new relesase artefacts and Javadocs by pushing a Gerrit patch for <https://git.eclipse.org/c/gerrit/www.eclipse.org/lyo.git/> repository.
1. Change all modifiers from the last release to SNAPSHOT/.qualifier to the next minor version (if a minor or a major release was done; no action is needed on a dedicated service branch).
1. Update all READMEs to include a new version modifier in the Maven instructions (can be combined with the previous action).
1. Write up a summary (changelog) of the release and
    - Update the release description on the [Lyo project page](https://projects.eclipse.org/projects/technology.lyo).
    - Send the release announcement to the 'lyo-dev' mailing list.
    - Post an announcement to the OSLC discussion forum.

Checklist item description
==========================

NB! If you have trouble seeing any of the links, make sure you have logged in on the webpage. Eclipse login process is hopelessly broken as sessions do not span subdomains, eg you'd have to log in twice to [https://projects.eclipse.org](https://projects.eclipse.org/) and [https://account.eclipse.org](https://account.eclipse.org/)

1 Release roadmap
------------------

Every time Lyo makes a release, it seems very clear what the main feature of the release is. As the time goes by, more and more stuff starts piling on and in the end, we end up with 20+ issues scheduled for the upcoming release just a few weeks before the release date. CQs, code reviews, and manual integration testing procedures make it virtually impossible to fit many issues into a tight schedule.

The key to a successful Lyo release is an efficient pipelining:

- File CQs as early as possible.
- Sync the patches to Lyo Core with the patches to Lyo Designer.
- Be ready to rebase & merge when a few key stakeholders are ready to do extensive testing.

Create a Wiki page in this wiki detailing:

- Version number. It also reflects whether the release is major, minor, or service.
    - It is helpful to perform two kinds of Bugzilla searches: look for the oldest issues and either close them as wontfix or schedule them; look for the issues postponed till 2.x.x and decide if this release is the time you finally deal with them!
    - Try to make sure you only put the issues for which you got a commitment to submit a patch from someone within the next few weeks. Otherwise, you have something close to 80% chance of doing the work yourself or postponing the issue till the next release.

The set of features is not set in stone and you can always release more, especially if the patches are very simple or concert security.

Note: It might be prudent to create the next milestone version at this stage. This way, as you get ready to release 2.4.0, any issue that has to be postponed, can be assigned to the 2.5.0 milestone in Bugzilla or Github.


2 Release entry
----------------

Eclipse requires every project to do something similar to what I described in the previous section, but in a more formal way. The most important difference is that the release date must be set here. A minor or a major release can only happen after a release review have taken place.

Release reviews will be discussed later, but for now you need to keep in mind that they take place on the first and third Wednesdays of the month. I prefer to set the release date to a Friday of the same week so that we have 2 days after the release have been approved to produce all the release artifacts. Do not worry, the date can be easily updated without any requests to webmaster etc. from the release webpage. Just click 'Edit' and give a new date.

The release entry can be created from the <https://projects.eclipse.org/projects/technology.lyo> project page.

![](https://lh3.googleusercontent.com/Ce5n6BkLUyYrVkxFVO1I2txPgOMQPHxZajCt3UjubPN9tYS6ErJ4tKY7fqNDYE8R11pVRSJ27qrXI4b0hKxyBb33jI9Eij44vmryuTiNfbBeN88vy9T1Iy3VdJ4UlCG5OA)

For now, we always select the 'Type B' due diligence. Type B means a full code scan (copypasted code etc.), while Type A only checks the license declaration for the project and each of its files (GPL code with the removed header will likely pass this check).

We had a long discussion with Sharon Corbett and Wayne Beaton regarding releasing some parts of Lyo under 'Type A'. We are still not sure how to properly release some parts under Type B release and some under Type A.

NB!  The version you input here will be matched to the Bugzilla target milestone to generate a list of issues (see the 'Issues' tab on the page of a particular release). We have not yet figured out how this would work with the multitude of repos we have on Github. I am actually considering to keep using Bugzilla but it is likely to frustrate the users.

NB! The release entry is used internally to pull the project versions, so you will be able to create an IP log for 2.4.0 only after you create the 2.4.0 release itself.

3 Working on the new release
-----------------------------

Make sure to file the CQs as soon as possible! See the details about how to do that in the next section.

We keep a simple approach of using master as a single dev branch and using feature branches to prepare code for review via Github pull requests (formerly Gerrit patches). The workflow is the following (for the Lyo committers with the write access):

- pull the most recent changes on 'master'
- create a new "feature" branch, preferably named
    - with a few simple keywords so that it is easier to switch between them -- if the change is small and submitted as a pull request without an accompanying Github issue;
    - using format 'b###-key-words' if there is a bug '###' targeted by this branch.
-   make changes and commit them
    - make sure to update the copyright headers with
        - the year
        - your name if there was a significant contribution
    - make sure that the 'artifactId' ALWAYS has a 'SNAPSHOT' ending unless it is a release commit
    -follow the code style
        - strip trailing space
        - use spaces
        - use the Google-like code style ([Eclipse formatter profiles for Lyo](https://gitlab.com/assume/docs/blob/master/kb/java/codestyle.md) are available for download)
        - but try to reformat only the code you have touched (to make the review process easier)
    - make sure you still add the Signed-off-by line; the Change-Id is no longer necessary.

NB! If you are working on a service release, make sure you have started by creating a '#.#-dev' branch off the 'v#.#.0' tag before preparing any pull requests. The subsequent pull requests shall target this development branch and not the master.

### Managing issues & pull requests

There are 3 ways to merge a pull request in Github. Please use Squash option most of the time (equivalent of how our process in Gerrit worked -- one merge creates a new commit on master).

-   If you had a large branch, which had other PRs merged into it, then you can use Rebase & merge.
-   Avoid classical merging in most cases, it will create a tangle of branches, which are not all that relevant given the small scale of our development process.

When a PR is merged, it is possible to automatically close issues associated with it. Just edit the description of the pull request and add a line saying "Closes #nnn" before you merge the PR.

Pull requests and issues are scattered across the projects, which makes it hard to track them (as opposed to a central Bugzilla). It can be resolved by putting all PRs and issues under the [Eclipse Lyo Github project board](https://github.com/orgs/eclipse/projects/1?fullscreen=true). Every time you open an issue or PR, make sure it is assigned the right project:\
    ![](https://lh3.googleusercontent.com/hDhWU3NHLKM987buxLfSQ1Veimt1Nv62LID6cAcF9xUv64KwP5zrA3-y913-GTnKSWn_1DS2trMhk-hZblOQpL9vw933sZkh38RZCY4Jh68Nh_QHI5u296xN5uQNc5yzNQ)

Please use labels to indicate if the issue stuck for some reason or when you have verified the correctness of the patch (Github only allows to do a +1 code review):\
    ![](https://lh3.googleusercontent.com/1W1lINcPX8nmnLnV7xh2fG7B5KuF2yBBXK-HS5-EhBM3YSvuuCLKcwhhiBKn7QpCQIwPGuRt3YlxYqL2eqH_WlAXIVBU2-mjmpLi2Ct-UpYfxlLgKclHtykgv2-hCMIlPw)

Existence of the GH issues and the corresponding PRs clutters the task board. What I do is to move the issue into the 'Blocked' swimlane once there is a PR for it. PR becomes the main task. When the PR is merged, it causes the issue to be closed. The project board is configured to move merged pull requests and closed issues into the 'Closed' swimlane.

4 Filing CQs
-------------

CQs must be filed:

- for each new library used,
- for each new version of the library used,
- for each transitive dependency of the library and their new versions.

NB! Eclipse libraries do not require CQs, so no need to CQ Jetty, or RDF4j etc.

The most reliable way to generate a list of the libraries that potentially need CQs is to get a complete list of dependencies via Maven:

`mvn dependency:list | grep :jar: | grep INFO | sort -u`

Such lists can also built at the level of the uberpom (more on this later), but you need to be careful to run this command separately on Maven projects which require Type B validated dependencies (most of Lyo) and on Maven projects that are fine with the Type A dependencies (currently, only 'lyo-validation' is such a project).

The easiest approach to reduce the workload is to write the output from 'sort' into a file and then diff it against the CQ dependency list from the previous release. The added entries in the diff are the ones that have to be CQed.

We only started to use this approach from Lyo 2.4.0 release and onwards, so it will be possible to do nice diffs from 2.5.0 onwards. The reason is that we only learned about the need to CQ transitive dependencies only after releasing 2.3.0. For the very same reason, we cannot trust the 2.4.0-SNAPSHOT..2.3.0 dependency diff to produce an exhaustive set of the libraries that require CQs, because we likely missed some transitive dependencies in the past.

- [ ] Jad leave some of your superpower CQ tips here.

PRO TIP: If the library is well-known and comes from a reputable source, for example Google Guava or Apache Jena, you can request a Parallel IP Process to be applied:

![](https://lh6.googleusercontent.com/nf6betkuGVLyZuRgImEQtegCbdaEBZn9XgreMrJ43oP6pE1v3g1-rks5YdovrtfhGy_MdjtMXVQS_yhpf4l2ON7QPHTXbBfAdR0eLM2cbWOzv_DvyeyV5uWsRmT5QWPtvA)

Parallel IP Process allows you to merge a pull request without waiting for the CQ to be finished. There is teeny-tiny chance that the commits from the pull request might have to be reverted in case some nasty stuff gets discovered.

5 Schedule a Release review
----------------------------

After you create a release entry, you will be prompted to schedule a review for it:

![](https://lh3.googleusercontent.com/wwUp57FHcaXwniJJA9oDWw2Q_pxcSl-ddhEqdWTMfUvkRp9dLMaZdFX8_nbb68l8xTSc_R95Vgb-C834JbTxjr4tD9b4Z3XlEKCiH3gzRWuQmZVRhKvXbkPvfX68n2QnJQ)

You will be given the next two "Wednesday" options:

![](https://lh6.googleusercontent.com/itarAC9a02g0LoVKXdppwBJ2Q1yb1wtSmhr8dklYlnCUh13b-1-v6YjUhsf_iM9aQj_RUnYoJ1-zAkVLVaTgzeI16W58nlDGFj1-9f9K9AC7a7QtFS_hF9ktHZj-Jquz5A)

I recommend to request the review when all CQs have been filed. Because the review will fail if you don't get the IP log reviewed. One trick is to schedule a review and request an IP log review when you still have a lot of CQs pending. Doing so will put pressure on the IP team and they will likely prioritise your CQ requests. There are two exceptions:

- you set a release date really soon -- Eclipse IP folks will get pretty mad at you.
- you set a release date [close to the Eclipse IDE release](https://en.wikipedia.org/wiki/Eclipse_(software)#Releases) (end of June) -- Eclipse IP folks will simply ignore all your CQ requests :)

6 IP Log review
----------------

From the same Project page an IP Log review can be requested:

![](https://lh3.googleusercontent.com/62hFDXZrjPbTFKSi_Enlyya4_trXOsGsjMN15zcO1o919KScRL6kKDVgwlLCOLWiZTWUOnQ3P1WqnAsBVdqa2mgjFoX2tVVrLiqh1pJkl31q49279gDEbY8eoZvzHY_m1g)

The IP Log review scheduling tool is quite clever and will guess the date by which an IP Log review must be done so that the Release review can commence:

![](https://lh6.googleusercontent.com/eKu1c3WWN6_7BeeUQCn3ITIQXrvLtorCBd0xYWzrcwT14ICGgQ5ZQLBtquVs4GusivtZQxK6oqWZ2c7r4LfGBLLNZFGpO4d4rbHM0m_dP8m0ODX2nyKfvqg20tJn_K2adg)

A CQ will be created that you can track:

![](https://lh5.googleusercontent.com/QxltvvUkyeDesp5mulr2xz-m0EgCxk_Z7ubdxzwWm2-H9cJwtR1nXuPxVK3pkUqT3z0LA1qsWnamcGZnXAUyMryb9vBCuX02qcQLvf0UH4C-6rexJGXPZ-JXgqnjWg0niQ)

7 Pass the Release Review
--------------------------

Eclipse EMO will typically create a Bugzilla bug at some point:

![](https://lh4.googleusercontent.com/tfJ5GHFLgaI8WU-nFwX2rHA4olq5QwpGjwEHyD9umbENduZQ9BSSyO0aNa4h1Ei7O1uLimq-ifQRaZi_FuYHaMBGLcOxzYeH9YljWuUFekzuCdwVJgmQUn0BPUWDiOD3IA)

I recommend to ask the PMC approval immediately once this bug has been filed by the EMO or once the IP Log review has concluded (whichever comes first).

### PMC Review Approval request

The best way, according to the handbook, is to go to the release record page and on that page click the 'Send Email to the PMC...' link:

![](https://lh6.googleusercontent.com/jouwKmry1yO2VvPr_tez_9iyFw0WlNss3jpqp7774wt0g_mG1IVN91hUi1HkOUN06PtXDYxxoQq81pPMJakArZDsXCwHqqh4r1jTGgs4cGUjOthekhVXqlg0u7h5hKmu1A)

The rationale for this is that the email will get prepopulated with the right email subject line to make things easy for the PMC.

NB! This will require you to join the 'technology-pmc' mailing list but it gets a lot of "spam" from all the other project leads. The nice way to fix this was to stay subscribed to the list but disable email delivery on the Mailman list options page. The page is no longer available after the redesign.

8 Preparing the repos for a release
------------------------------------

Lyo delivers two main kinds of artefacts:

- JARs in the Eclipse Maven repo
- Eclipse Plugins as a P2 update site

The first is fully automated, the latter requires manual copy operation once the edge build is over.

The content that is currently included in the release is (repos and projects):

1.  lyo.core

-   Oslc4j-core-build

1.  Oslc-query

2.  Oslc-trs

3.  Oslc4j-core

4.  Oslc4j-jena-provider

5.  Oslc4j-json4j-provider

6.  Oslc4j-utils

7.  oslc4j-wink

-   (oslc4j-registry)

-   (oslc4j-stockquote-common)

-   (oslc4j-stockquote-sample)

-   (oslc4j-stockquote-test)

-   (oslc4j-test-build)

-   (oslc-query-samples)

3.  lyo.server

-   lyo-server-build

-   oauth-core

-   oauth-consumer-store

-   oauth-webapp

-   (hudson-oslc-auto)

-   (oauth.sample)

5.  lyo.clients

-   oslc-java-client

-   oslc-java-samples

-   (oauth-test)

7.  Org.eclipse.lyo.tools (Delivers the eclipse plugin)

-   Update versions in pom.xml files 2.3.0-SNAPSHOT ---> 2.3.0.M3

-   Update versions in manifest.mf for bundle dependencies between plugins - 2.3.0.qualifier ---> 2.3.0.M3 so that the tools and OSLC4J versions match.

9.  [lyo-store](https://github.com/eclipse/lyo-store)

10. [lyo-validation](https://github.com/eclipse/lyo-validation)

### TODO add the TRS repos

There is a large number of other repos and projects that have fallen behind including the Bugzilla adapter sample, and the various OSLC reference implementations. Eventually these should be refactored, moved to GitHub and updated as needed.

In order to push a release version of the artefact, the following needs to be done:

1. Make sure you start releasing (ie merging to master the version change patches) in the right order. The right order is the one where no release artefact has SNAPSHOT dependencies. So, release Core first, Client next --- you got the idea (see the repos and project above, they're in the right order).
2. Release Lyo Designer & OSLC4J (all of it) at the same time.
3. Change Maven artefact versions from #.#.#-SNAPSHOT to #.#.# OR #.#.#.M#. Use 'mvn versions:set -DnewVersion=#.#.#' command to do that and then push it to gerrit for review. Note this may miss some version identifiers. Grep to be sure you got them all.
4.  Change Eclipse plugin versions from #.#.#.qualifier (in MANIFEST.MF) and #.#.#-SNAPSHOT (in Tycho POM files) to #.#.#.RELEASE (see below for the explanation) or #.#.#.M#. Use tycho-set-versions plugin if you want.
5. Change JSP template strings (in .mtl files) from #.#.#-SNAPSHOT to #.#.# (these have been removed, no need to updated anymore)
6. Merge the patches in the right order AND wait for the full build after merge to master to finish before merging a patch on a repo that depends on the release artefacts of the said patch.

NB! For the §4, observe the differences in the version handling between Maven and OSGi (ie Eclipse Plugins):

![](https://lh6.googleusercontent.com/YvaXG2FlYRv6j1aWLfpwvnIqhE309MFJimlzgBrrjt-snKZuN_3TgT02D0kl_a7Bnpqy0rfBIIA9SwpdM6UnjlyGKopXgjOFMExFSxdosZ3ZttBTJvrA06MUwGw-7vczRw)

NB! For the §6, you the Retrigger functionality of Jenkins to rebuild a failed build that was missing release versions of the upstream artefacts once the upstream build is completed:

![](https://lh6.googleusercontent.com/StskbKG7nAETJuVy6XptPugnjbQPjed2YbsB8wzbR5Ss4Qv4rY1-0c7pkGM14Oq7PK68YRmS5MIKUoFrEBcXoboOJWZAsVRioORoa00LZDG1qZsC0xc_8svQBLhwt-SXHQ)

- [ ] we need to write up a strict checklist for manual triggering of the Lyo Designer build configurations.

NB! The order of the release pull request merging matters: first, you should merge lyo.core; then, you should wait for the Jenkins build to get triggered and finish; only then you can proceed to merging lyo.client & lyo.server release PRs and after them, the PRs for the rest of the repos.

NB! The following locations must be checked for the right artifacts:

-   Maven JARs <https://repo.eclipse.org/content/repositories/lyo-releases/org/eclipse/lyo/>
-   P2 site <http://download.eclipse.org/lyo/p2/stable/?d>
-   Javadocs <http://download.eclipse.org/lyo/docs/?d>

Useful links
------------

- [Github task board](https://github.com/orgs/eclipse/projects/1?fullscreen=true)
- [Lyo repositories under Eclipse](https://github.com/orgs/eclipse/teams/eclipse-lyo/repositories)
- [Lyo repositories under OSLC](https://github.com/orgs/OSLC/teams/lyo/repositories)