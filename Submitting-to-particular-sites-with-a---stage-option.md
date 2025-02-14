# Submitting to particular sites with a ---stage option

Sometimes it is convenient to bundle options for things like routing to
a particular site in a stage, something like:

    [stage_osc]
    submit.site      =OSC
    submit.l_1       =&#39;+JobFactoryType=\"itb\"&#39;
    submit.l_2       =&#39;+RequiredOS=\"rhel6\"&#39;
    submit.resource-provides      = usage_model=OFFSITE

Then you can use
**`fife_launch -c my.cfg --stage generate --stage osc`** to run your
regular generation stage but at OSC.
