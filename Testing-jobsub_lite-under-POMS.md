If you want to use production POMS to test jobsub_lite, you have currently to do some gymnastics.
For the moment, I recommend putting these in a POMS login_setup config, then you can choose that
login_setup for a given campaign to test.   It also needs to be a login_setup because you need to 
point at a different launch host.

So in the POMS menu, under Configure Work, choose "Compose Login Setup"; pick one of your existing
ones and clone it with the double-file icon: <span style="font-family: Font Awesome 5 Free"> &#xf0c5;</span>

