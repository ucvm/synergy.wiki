
Many of us learn how to use R interactively on our laptops, most often along with RStudio.  However, when your task is long-running or requires much memory or cores you may find yourself wondering how you might run your code on synergy.  The purpose of this guide is to show you how to do just that.

## No RStudio

The first thing to ingrain into your mind is that RStudio is not available on synergy becuase the point of a compute cluster is to run your jobs in batch and _not_ interactively.  But of course RStudio is not R (you know that, right?) so no problems :bowtie:

Ok, so you can't use RStudio.  So don't panic, below is outlined a recommended workflow that will allow you to do much of your R-work in RStudio but push the heavy lifting to the cluster.

