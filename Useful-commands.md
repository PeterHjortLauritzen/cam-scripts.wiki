### quota info:

```gladequota```

That should show your usage on /glade/campaign, /glade/campaign, /glade/u/home, etc.

### interactive node on Casper (from Derecho):

qsub -I -X  -l select=1:ncpus=1:mem=200GB -A P93300042 -q casper@casper-pbs -l walltime=12:00:00

### Check out externals

bin/git-fleximod update