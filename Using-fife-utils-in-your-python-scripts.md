# Using fife utils in your python scripts

If you want to use the fife utils tools in your python scripts, most of
their behaviours are available through importing the fife_sam_utils
module (as of v3_2\_6 and later).

For example:

    import fife_sam_utils 

    fife_sam_utils.setup_environ(experiment=&#39;dune&#39;) 

    filename=&#39;mcc11_protoDUNE_sp_reco_12301313_0_2959144d-502c-4d7d-8591-0a6b7a85a3b4.root&#39; 
    tapesused = set() 
    count = {} 

    ds = fife_sam_utils.fake_file_dataset(filename) 
    res = fife_sam_utils.validate( ds, list_tapes = tapesused, locality = count ) 

    print("found all locations:", res == 0) 
    print("found tapesused: " , tapesused) 
    print("found locality:" , count) 

There are a couple of things to be aware of:

-   initial setup
    -   **`setup_environ(experiment=&#39;xxx&#39;)`** will get things
        setup
-   datasets to operate on
    -   **`ds = fake_file_dataset(filename)`** makes a one-file fake
        dataset (This doesn\'t **declare** a dataset. It just makes a
        python object that looks like the python object we use to
        represent a dataset.)
    -   **`ds = dataset(name)`** makes a whole dataset representation
-   Operations on datasets:
    -   **`clone(dataset, destination_path, experiment=&#39;xxx&#39;, ...)`**
        copies files to dest if not there
    -   **`unclone(dataset, delete_match, experiment=&#39;xxx&#39;,...)`**
        removes file locations matching delete_match regexp
    -   **`validate(dataset, experiment=&#39;xxx&#39;,...)`** reviews
        file locations and makes sure they actually exist, example above
        shows how to extract tapes used and locality counts.

These routines actually cover most of the sam_xxx_dataset routines, in
one permutation or other. If you read through\
the scripts, the other optional arguments are used to implement command
line options like "---just_say", or "---prune".

You can use the iterators to go through the files in a dataset and look
at their metadata, etc.


    import fife_sam_utils
    import samweb_client

    experiment=&#39;samdev&#39;
    fife_sam_utils.setup_environ(experiment=experiment) 

    samweb = samweb_client.SAMWebClient(experiment=experiment)

    dname = "gen_cfg"
    d = fife_sam_utils.dataset(dname)
    for f in d.file_iterator():
        md = samweb.getMetadata(f)
        print(f, md)
