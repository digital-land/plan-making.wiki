# Introduction
As part of this project, users will be required to use the pages and components we have developed in their existing websites. This brings the problem of how do we get our code onto their website in a simple way.

One way for us to get our DLUHC pages and components onto a wide range of websites is to allow users to include our compiled JavaScript file in their website in a script tag. LPAs could download this JS file locally but a simpler and more robust solution is to have a CDN (Content Delivery Network) host the file. This hosted file's URL could then be used instead of a local file.

This solution requires less and simpler steps for the user but also comes with the benefit of allowing the file to be updated without requiring all users to update their local version.

When looking at CDNs there are a few key attributes we need to take into consideration.
 - Is it easy to set up and maintain?
 - How much does it cost?
 - How easy is it to update the files?
 - Are there any rate limits?
 - Are there any file size limits?

Below are some commonly used CDNs and the pros and cons relating to the above criteria.

# CDNs

## [JsDelivr](https://www.jsdelivr.com/)

JsDelivr is a free CDN designed for use with open source projects. If your GitHub repo is public, you simply need to craft the url yourself and try to access the file. This will then create a cache of the project and start hosting the files for you.

The problems with JsDelivr are how long it caches each branch for (7 days) as well as potentially the file size limits.

**Pros**
 - Quick and easy to use (doesn't even require an account)
 - Can just host the files from the git repo or npm, no extra deployment steps
 - There are no bandwidth limits or premium features, its completely free to use by anybody

**Cons**
 - Updating the main / "Latest" branch can take up to 7 days
	 - New branches will take less time as they are not already cached
 - Packages larger than 50MB or single files larger than 20 MB (in case of GitHub) are not supported by default

## [cdnjs](https://cdnjs.com/)
cdnjs is another free CDN that is designed for open source project. The main difference between cdnjs and other CDNs is how the files are hosted. Instead of accessing a GitHub repo directly, cdnjs requires developers to upload their files into the cdnjs repo manually. This is done by PRs (Pull Requests) that are approved then merged by a bot.

The problem with this CDN is that even though its free, it requires your project to already be established and approved by their team. Their website states "Please make sure it's not a personal project, we have a basic requirement for the popularity, like 100 stars on GitHub or 500 downloads/month on npm registry.". This would probably be too big of a hurdle for this project.

**Pros**
 - Instantly updates the cache when we push changes
 - Holds all the different version numbers for us so we don't need to have separate branches for each, tags will work fine.

**Cons**
 - Requires us to submit our new versions as a PR to their repo
 - Requires our app to get approved first, not freely accessible to any project
	 - "please make sure it's not a personal project, we have a basic requirement for the popularity, like 100 stars on GitHub or 500 downloads/month on npm registry."

## [Statically](https://statically.io/)

Statically is very similar to JsDelivr. It works on public GitHub repositories and hosts the files directly for you. The core difference between the two are how long it caches files for. Where JsDelivr will take up to 7 days to update an existing branch, Statically only caches for 1 day on specified key branches, all over branches are cached for a year.

With this in mind, if we only care for frequently updating a "latest" version and having other version's on their own branch this is a better solution that JsDelivr. For more details on this see "Breaking Changes and Branching Strategy" in the Additional Notes.


**Pros**
 - Quick and easy to use
 - Can just host the files from the git repo or npm, no extra deployment steps
 - All files will be cached on the CDN for 1 year, except for these listed branch that are cached for only 1 day:
	 - main
	 - master
	 - dev
	 - develop
	 - gh-pages
 - Has no bandwidth limit
	
**Cons**
 - The file size limit is 30MB
 - Not as well established as other CDNs

## [Fastly](https://www.fastly.com/)

Fastly is the only paid CDN in this list. This is a more conventional CDN (and actually powers most the free ones above). This CDN allows its users to have their own account which has ownership over the files that are hosted, rather than being driven by GitHub. This means that caching and updating is completely up to the user. However this does mean there needs to be some ownership over the account which could be a problem if there is a lack of a team supporting it.

**Pros**
 - Full control over when files are updated or new versions are added
 - Dedicated hosting allows any files to be hosted
 - Not tied to Github (Github can also be private)
 - Can be any file size
 - Has built in health checks

**Cons**
 - Requires someone to have ownership over the Fastly account
 - Costs and is dependent on number of requests
	 - Pricing can be found [here](https://www.fastly.com/pricing).
	 - File size affects price

# Recommendation

For this proof of concept and final solution I recommend that Statically is used if the project can be fully open source. 
Looking at the initial list of criteria defined at the start of this document, it out performs all the other CDNs listed in all categories other than file size limit. 

**Setup** - Statically is simpler than Fastly and cdnjs and on par with JsDelivr since it just works off the existing GitHub repository.

**Cost** - Statically is free like JsDelivr and cdnjs.

**Updating** - Updates when files are updated on GitHub, no extra steps required and does it faster than JsDelivr.

**Rate limits** - No

**File Size Limits** - Yes 30mb per file.

Statically is on par or better than the other CDNs in all these categories excluding the file size limits. However the 30mb file size is more than enough for the POC and should cover actual production development for a significant size. This is the one criteria that will need to be monitored as development continues. Changing the CDN in the future is a fairly easy task for developers but getting all your users to update their URLs would be a very difficult task.

## Additional notes

### Branching Strategy, Breaking Changes and Release Rollbacks
Despite what CDN is selected we will most likely want users to use the latest version of our library so that they get all bug fixes and updates. They can do this via the CDN if we have a branch that is regularly updated with the latest stable solution. This also means that we can have a static URL in our step by step guide making it simpler for users. This would just be our "main" or "master" branch in the case of the open source CDNs. 

We would also be able to host specific version for the more tech savvy users. Each version (including the latest) could be on their own branch allowing users to get specific versions via the CDN. For example the "main" branch could always have the most up to date stable release of our component library, lets say this is version "1.2.3". Release "1.2.3" would also exist on its own branch called "v1.2.3". A future version "1.4.5" could be hosted on a branch "v1.4.5" if a user needed a new feature but we didnt want this unstable version releasing to all users.

There are a few problems with this method and generally with using cached CDNs that need more discussion.

Firstly if we have and suggest a "Latest" branch, we need to be very careful of breaking changes as this we require all our users to potentially update any data files / configs relating to our library. Since we are being data driven this hopefully shouldn't happen often but a strategy for handling it should be in place.

Another problem is release rollback. Commonly when releasing new code, there is a rollback strategy in case there is a bug that has been missed or generally a problem with the new code. With the free CDNs above, they all cache for a minimum of one day. This will make any release process and rollback very difficult. It could be a day before the new code is delivered to a user and if there is a mistake, a day before we can roll back to a previous version.

These problems require further discussion and a plan writing down.
