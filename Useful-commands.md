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

git fetch upstream --prune # fetch latest from upstream

git merge upstream/development --allow-unrelated-histories # merge upstream "development"

Resolve conflicts (see messages in terminal), then:
git add -A
git commit
git push origin CAM-SIMA-dycore-update