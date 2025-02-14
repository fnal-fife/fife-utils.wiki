# Running fife_launch Jobs locally for debugging

There are several options for running locally:

-   using ---fake with fife_launch to use fake_jobsub to run locally
-   using ---dry_run to print the launch command and copying out the\
    fife_wrap command and options to run locally.

In either case, adding `debug = true` in the `[job_setup]` section of
your fife_launch config file is recommended to get more information from
fife_wrap on what it is doing.

## Using fife_launch ---fake

The most complete emulation of running the job, but locally, is to run
fife_launch with ---fake, which will use the "fake_jobsub" script in
fife_utils to run the job(s) locally.\
It will actually submit a job with jobsbub that won\'t run, extract the
files from it (jobsub\'s wrapper scripts, etc.), and then run the job
wrapper scripts locally. It tries to emulate DAGS as well, if present.

It prints a list like:

    Fake 286471642781745.1 is pid 28765
    Fake 286471642781745.2 is pid ...
    ...
    Job output will be in /tmp/fake_jobsub_work28647_1642781745

The processes all run on the local machine, as you, so you can strace
them or attach to them with gdb or whatever, and the\
job output appears in the .out and .err files in the job output
directory in real time.

You can run "watch -n 10 ps ---forest -u \$USER" in another window on
the same host to keep an eye on all the processes running to see what to
attach to, etc.

## Using fife_launch ---dry_run

You can run fife_launch with ---dry_run, and it will print out the
jobsub_submit command it would run with fife_wrap command it would run
(and then it runs fife_wrap with the ---dry-run option to show what that
would do).

You can copy and paste the fife_wrap command from its output and run it
interactively for debugging.

Just copy from after the file;// to the end of the launch command.\
For example:

  ------------------------------------------------------------------------------------ ----------------------------------------------------------------------------------------------------------------------------
  `<bel-kwinith>$ fife_launch --dry_run -c printenv_job.cfg                            
  Pre-launch checks:                                                                   
  Then I would run:                                                                    
  -----                                                                                
  set -x`                                                                              

  [`GROUP=fermilab; export GROUP                                                       
  export IFDH_DEBUG=&#39;1&#39;                                                        
  export SAM_EXPERIMENT=&#39;samdev&#39;                                               
  export SAM_GROUP=&#39;fermilab&#39;                                                  
  export SAM_STATION=&#39;samdev&#39;                                                  
  export CPN_LOCK_GROUP=&#39;gpcf&#39;`]{style="background:yellow;"}                   

  `jobsub_submit \                                                                     
    -e IFDH_DEBUG \                                                                    
    -e SAM_EXPERIMENT \                                                                
    -e SAM_GROUP \                                                                     
    -e SAM_STATION \                                                                   
    -e CPN_LOCK_GROUP \                                                                
    -G fermilab  \                                                                     
    --resource-provides=usage_model=OPPORTUNISTIC,DEDICATED  \                         
    --generate-email-summary \                                                         
    --expected-lifetime=1h  \`                                                         

  @ file:///@                                                                          [`//grid/fermiapp/products/common/db/../prd/fife_utils/v3_5_0/NULL/libexec/fife_wrap\ `]{style="background-color:yellow;"}

  %{background:yellow}@ ---debug \\\                                                   
  ---find_setups \\\                                                                   
  ---export-unquote \'TIMESTAMP%3D%24%28date%20%2B%25Y%25m%25dT%25H%25M%25S%29\' \\\   
  ---addoutput \'\*.txt\' \\\                                                          
  ---dest \'/pnfs/nova/scratch/users/mengel\' \\\                                      
  ---exe /usr/bin/printenv \\\                                                         
  ---exe /bin/true \\\                                                                 
  ---exe /bin/true \\\                                                                 
  ---exe /bin/true \\\                                                                 
  --- \\\                                                                              
  --- \\\                                                                              
  --- \\\                                                                              
  --- \\\                                                                              
  @%                                                                                   

  `-----                                                                               
  ... which would, in the job, do:                                                     
  -----                                                                                
  ...`                                                                                 
  ------------------------------------------------------------------------------------ ----------------------------------------------------------------------------------------------------------------------------

If you copy and paste first the `export` commands, and then from just
after the `file://` to just before the `-----` (highlighted in yellow,
above) you get the fife_wrap command you can run interactively. In the
example above that would be:

    GROUP=fermilab; export GROUP
    export IFDH_DEBUG=&#39;1&#39;
    export SAM_EXPERIMENT=&#39;samdev&#39;
    export SAM_GROUP=&#39;fermilab&#39;
    export SAM_STATION=&#39;samdev&#39;
    export CPN_LOCK_GROUP=&#39;gpcf&#39;
    //grid/fermiapp/products/common/db/../prd/fife_utils/v3_5_0/NULL/libexec/fife_wrap \
        --debug \
        --find_setups \
        --export-unquote &#39;TIMESTAMP%3D%24%28date%20%2B%25Y%25m%25dT%25H%25M%25S%29&#39; \
        --addoutput &#39;*.txt&#39; \
        --dest &#39;/pnfs/nova/scratch/users/mengel&#39; \
      --exe  /usr/bin/printenv \
      --exe  /bin/true \
      --exe  /bin/true \
      --exe  /bin/true \
     -- \
     -- \
     -- \
     -- \
