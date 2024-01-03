# CCPP physics code management meeting notes
----------------
## Date: Wed 3 Jan 2024
Attendees: Jordan, Andrew, Soren, Lisa, Laura, Fanglin, Dustin, Jesse, Michael K., Qingfu, Adam, Jim, Weiwei, Joe, Ligia, and Lulin

**Topic 1**: Discussions about the origins of the code for Tiedtke convection and the question that was raised about possible restrictions of its use in certain scenarios, such as operations.

Fanglin: https://docs.google.com/document/d/13i2knlHCxWNYU1DT9eaNZw_o7HMTTaixei4LCid0IdE/edit.

In short, there is no concern using it for operations. The updated version of the convection scheme from ECMWF will be released open-source (apache-2) soon. 

MPAS version with the scale-awareness is ready. We need to discuss how to unify in the CCPP version. Wei Wang will be back around mid January. We should discuss with Wei about this unification effort. 

Laura: The MPAS version is somewhat CCPP compliant but not fully ready CCPPized. 

Jim: Modifications are still needed to adapt the scheme for NEPTUNE. 

Fanglin: 

Ligia: Question to Laura about keeping different code bases. 

Laura: Since differences exist among different groups using the scheme, it is difficult to have just one unified code base. 

Fanglin: Question to Qingfu about which version EMC is testing. Qingfu responded as the PR from Matus. 

Fanglin: Question to Jim about NRL's plan of moving forward using the scheme for operations. Jim: Will work with the CCPP code management. 

Both Fanglin and Jim found biases in the tropic induced by the scheme. 

Jesse: CGD is CCPPizing a certain version of the scheme from MMM. Is it the same in the PR or a different version? Laura: Some developments from MMM were made to the code since it was handed to CGD. 



**Chat:**
Fanglin Yang - NOAA Federal2:02 PM

https://docs.google.com/document/d/13i2knlHCxWNYU1DT9eaNZw_o7HMTTaixei4LCid0IdE/edit

Andrew Hazelton - NOAA Affiliate2:11 PM

Once the latest (scale-aware) version of scheme is in CCPP, is it fairly straightforward to bring it into UFS applications (like HAFS) or is it still fairly complicated?

Dustin Swales - NOAA Federal2:19 PM

For a centralized repository to work, the code needs to be model agnsostic, which requires work.

Fanglin Yang - NOAA Federal2:19 PM

https://docs.google.com/document/d/13i2knlHCxWNYU1DT9eaNZw_o7HMTTaixei4LCid0IdE/edit   pasted one more time for those came late

Ligia Bernardet - NOAA Federal2:22 PM

This is the PR from Matus: https://github.com/NCAR/ccpp-physics/pull/1025

Qingfu Liu - NOAA Federal2:23 PM

https://github.com/NCAR/ccpp-physics/pull/1025

Lisa Bengtsson - NOAA Federal2:31 PM

It has many similarities to ECMWFs operational version, it even references the latest cycles from IFS r36, copied straight from operational code (or open IFS) using the exact code formulation for updraft entr/detr revisions that hasn't been published. I think we need to acknowledge the developers at ECMWF!

Fanglin Yang - NOAA Federal2:32 PM

@Lisa, are you referring to the CCPP version or the PMAS/WRF version ?

