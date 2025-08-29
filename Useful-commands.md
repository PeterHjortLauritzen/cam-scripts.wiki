### quota info:

```gladequota```

That should show your usage on /glade/campaign, /glade/campaign, /glade/u/home, etc.

### interactive node on Casper (from Derecho):

qsub -I -X  -l select=1:ncpus=1:mem=200GB -A P93300042 -q casper@casper-pbs -l walltime=12:00:00

### Check out externals

bin/git-fleximod update

### Merge remote tracking branch into my fork (CAM-SIMA)


git checkout CAM-SIMA-dycore-update # be on your work branch

git branch backup/CAM-SIMA-dycore-update # safety snapshot

git remote add upstream https://github.com/ESCOMP/CAM-SIMA.git

git fetch upstream --prune # fetch latest from upstream

git merge upstream/development --allow-unrelated-histories # merge upstream "development"

Resolve conflicts (see messages in terminal), i.e. open file(s):
```
<<<<<<< HEAD
   ! This is your version (from CAM-SIMA-dycore-update)
   call my_dycore_init()
=======
   ! This is the upstream version (from upstream/development)
   call dyn_init_driver()
>>>>>>> upstream/development
```

View just conflicting files:

git diff --name-only --diff-filter=U

When done, mark file(s) resolved. In this example:

git add src/dynamics/se/dyn_comp.F90

You’ll see which files still have unresolved conflicts (dyn_comp.F90 in your case).


git add -A
git commit
git push origin CAM-SIMA-dycore-update

# Emacs

Query replace on Mac

Literal: M-% → Option–Shift–5 (or Esc, then %)

Regex: C-M-% → Control–Option–Shift–5 (or Esc, then C-%)