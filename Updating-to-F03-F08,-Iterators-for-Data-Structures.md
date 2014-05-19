### Overview:
This article addresses two separate but related topics of interest; The implementation of iterators for the principal data structures in the model and the potential benefits, difficulties, and motivations for adopting the Fortran 2003 or Fortran 2008 standards. Information about these standards, object oriented programming, and compiler compatibility can be found below.

It should be noted that no portion of the current mainline appears to be incompatible with either of these standards; In principle one could take ED as it is, add most of the new F08 features, build it with a
compiler supporting these, and have no problems. In fact, compilers with support for F03/F08 features even recognize *.f90 files as 'free form' rather than Fortran 90/95 specific. These points in themselves provide a strong argument in favor of 'updating' ED, because updating really means using modern compilers and OK-ing the use of newer features, thereby providing ED developers a larger toolkit and potentially generating better executables.


### The Case for Implementing a Traversable Data Structure:
Adding variables to ED is a time consuming, tedious, and potentially error prone task. Every new variable must be added to the subroutines that will allocate, deallocate, nullify, initialize, rescale, copy, integrate, average, and output it, to give an incomplete list. Additionally, when dealing with a variable's integrations there are frequently hierarchies of nested conditionals to negotiate in properly accomplishing these tasks; A diagnostic variable in ED is likely to have 5 corresponding integration variables (daily, daily mean, monthly mean, monthly mean of diurnal cycle, polygon averages) which will all need to be added to these subroutines as well, within various conditionals. As variable types (i.e. 13C vs total C) proliferate this problem will only get worse. 

Consider the following code: One pernicious bug in creating output for a new variable, lassim_resp (leaf assimilate respiration) was recently resolved when the following code was amended:


```
subroutine reset_averaged_vars(cgrid)
...
cohortloop: do ico=1,cpatch%ncohorts
    cpatch%leaf_respiration(ico)      = 0.0
    cpatch%root_respiration(ico)      = 0.0
    ...
       if (c_alloc_flg > 0) then
          cpatch%lassim_resp      (ico)  = 0.0
          cpatch%today_lassim_resp(ico)  = 0.0
       end if
...
end subroutine reset_averaged_vars
```
to remove today_lassim_resp. That is, it was changed to the code:
```
subroutine reset_averaged_vars(cgrid)
...
cohortloop: do ico=1,cpatch%ncohorts
    cpatch%leaf_respiration(ico)      = 0.0
    cpatch%root_respiration(ico)      = 0.0
    ...
       if (c_alloc_flg > 0) then
          cpatch%lassim_resp      (ico)  = 0.0
       end if
...
end subroutine reset_averaged_vars
```


which resolved an anomalously low integration of the lassim_var. With 20/20 hindsight, it is clear the daily integration should not have been zeroed here. But given that e.g. leaf_resp and today_leaf_resp are paired in _many_ routines pepperred throughout the model, it was an easy bug to create and a difficult bug to find.

Consider now the following piece of code, also from average_utils:

```
patchloop: do ipa=1,csite%npatches

   csite%today_A_decomp (ipa) = csite%today_A_decomp(ipa)  * timefac1
   csite%today_Af_decomp(ipa) = csite%today_Af_decomp(ipa) * timefac1

   !----- Copy the decomposition terms to the daily mean if they are sought. -----!
   if (save_daily) then
      csite%dmean_A_decomp(ipa)  = csite%today_A_decomp(ipa)
      csite%dmean_Af_decomp(ipa) = csite%today_Af_decomp(ipa)
      !----- Integrate the monthly mean. -----------------------------------------!
      if (save_monthly) then
         csite%mmean_A_decomp(ipa)  = csite%mmean_A_decomp(ipa)                   &
                                    + csite%dmean_A_decomp(ipa)
         csite%mmean_Af_decomp(ipa) = csite%mmean_Af_decomp(ipa)                  &
                                    + csite%dmean_Af_decomp(ipa)
      end if
   end if

   cpatch => csite%patch(ipa)

   !----- Included a loop so it won't crash with empty cohorts... ----------------!
   cohortloop: do ico=1,cpatch%ncohorts
      !---------------------------------------------------------------------------!
      !     Normalise the variables used to compute carbon balance.               !
      !---------------------------------------------------------------------------!
      cpatch%today_gpp          (ico) = cpatch%today_gpp          (ico) * timefac1
      cpatch%today_gpp_pot      (ico) = cpatch%today_gpp_pot      (ico) * timefac1
      cpatch%today_gpp_lightmax (ico) = cpatch%today_gpp_lightmax (ico) * timefac1
      cpatch%today_gpp_moistmax (ico) = cpatch%today_gpp_moistmax (ico) * timefac1
      cpatch%today_leaf_resp    (ico) = cpatch%today_leaf_resp    (ico) * timefac1
      cpatch%today_root_resp    (ico) = cpatch%today_root_resp    (ico) * timefac1
               
      if (c_alloc_flg > 0) then
         cpatch%today_lassim_resp(ico) = cpatch%today_lassim_resp(ico) * timefac1
      end if
      if (c13af > 0) then !!!DSC!!!
         cpatch%today_gpp_C13      (ico) = cpatch%today_gpp_C13      (ico)*timefac1
         cpatch%today_leaf_resp_C13(ico) = cpatch%today_leaf_resp_C13(ico)*timefac1
         cpatch%today_root_resp_C13(ico) = cpatch%today_root_resp_C13(ico)*timefac1
         if (c_alloc_flg > 0) then
            cpatch%today_lassim_resp_C13(ico) = cpatch%today_lassim_resp_C13(ico) * timefac1
         end if
      end if
      !---------------------------------------------------------------------------!

      !---------------------------------------------------------------------------!
      !    We now update the daily means of GPP, and leaf and root respiration,   !
      ! and we convert them to kgC/plant/yr.                                      !
      !---------------------------------------------------------------------------!
      if (save_daily) then
         cpatch%dmean_gpp(ico)       = cpatch%today_gpp(ico)                      &
                                     * umols_2_kgCyr / cpatch%nplant(ico)
         cpatch%dmean_leaf_resp(ico) = cpatch%today_leaf_resp(ico)                &
                                     * umols_2_kgCyr / cpatch%nplant(ico)
         cpatch%dmean_root_resp(ico) = cpatch%today_root_resp(ico)                &
                                     * umols_2_kgCyr / cpatch%nplant(ico)
         pss_gpp                     = pss_gpp                                    &
                                     + cpatch%today_gpp(ico)                      &
                                     * csite%area(ipa)                            &
                                     * umols_2_kgCyr                           
         pss_leaf_resp               = pss_leaf_resp                              &
                                     + cpatch%today_leaf_resp(ico)                &
                                     * csite%area(ipa)                            &
                                     * umols_2_kgCyr
         pss_root_resp               = pss_root_resp                              &
                                     + cpatch%today_root_resp(ico)                &
                                     * csite%area(ipa)                            &
                                     * umols_2_kgCyr
         if (c_alloc_flg > 0) then
            cpatch%dmean_lassim_resp(ico) = cpatch%today_lassim_resp(ico)         &
                                            * umols_2_kgCyr / cpatch%nplant(ico)
         end if
         if (c13af > 0) then !!!DSC!!!
            cpatch%dmean_gpp_C13(ico)  = cpatch%today_gpp_C13(ico)                &
                                       * umols_2_kgCyr / cpatch%nplant(ico)
            cpatch%dmean_leaf_resp_C13(ico) = cpatch%today_leaf_resp_C13(ico)     &
                                            * umols_2_kgCyr / cpatch%nplant(ico)
            cpatch%dmean_root_resp_C13(ico) = cpatch%today_root_resp_C13(ico)     &
                                            * umols_2_kgCyr / cpatch%nplant(ico)

            pss_gpp_C13             = pss_gpp_C13                                 &
                                    + cpatch%today_gpp_C13(ico)                   &
                                    * csite%area(ipa)                             &
                                    * umols_2_kgCyr                           
            pss_leaf_resp_C13       = pss_leaf_resp_C13                           &
                                    + cpatch%today_leaf_resp_C13(ico)             &
                                    * csite%area(ipa)                             &
                                    * umols_2_kgCyr
            pss_root_resp_C13       = pss_root_resp_C13                           &
                                    + cpatch%today_root_resp_C13(ico)             &
                                    * csite%area(ipa)                             &
                                    * umols_2_kgCyr
            if (c_alloc_flg > 0) then
               cpatch%dmean_lassim_resp_C13(ico) = cpatch%today_lassim_resp_C13(ico)&
                                               * umols_2_kgCyr / cpatch%nplant(ico)
            end if
         end if
      end if
      !---------------------------------------------------------------------------!


      !---------------------------------------------------------------------------!
      !    We update the following monthly means here because these dmean vari-   !
      ! ables will be discarded before integrate_ed_monthly_output_vars is        !
      ! called.                                                                   !
      !---------------------------------------------------------------------------!
      if (save_monthly) then 
         cpatch%mmean_gpp(ico)           = cpatch%mmean_gpp(ico)                  &
                                         + cpatch%dmean_gpp(ico)
         cpatch%mmean_leaf_resp(ico)     = cpatch%mmean_leaf_resp(ico)            &
                                         + cpatch%dmean_leaf_resp(ico)
         cpatch%mmean_root_resp(ico)     = cpatch%mmean_root_resp(ico)            &
                                         + cpatch%dmean_root_resp(ico)
         if (c_alloc_flg > 0) then
            cpatch%mmean_lassim_resp(ico)= cpatch%mmean_lassim_resp(ico)          &
                                           + cpatch%dmean_lassim_resp(ico)
         end if
         if (c13af > 0) then !!!DSC!!!
            cpatch%mmean_gpp_C13(ico)       = cpatch%mmean_gpp_C13(ico)           &
                                            + cpatch%dmean_gpp_C13(ico)
            cpatch%mmean_leaf_resp_C13(ico) = cpatch%mmean_leaf_resp_C13(ico)     &
                                            + cpatch%dmean_leaf_resp_C13(ico)
            cpatch%mmean_root_resp_C13(ico) = cpatch%mmean_root_resp_C13(ico)     &
                                            + cpatch%dmean_root_resp_C13(ico)
            if (c_alloc_flg > 0) then
               cpatch%mmean_lassim_resp_C13(ico)= cpatch%mmean_lassim_resp_C13(ico)&
                                              + cpatch%dmean_lassim_resp_C13(ico)
            end if
         end if
      end if
      !---------------------------------------------------------------------------!
   end do cohortloop
   !------------------------------------------------------------------------------!
end do patchloop
```
The first interesting thing to note here is that at the site level save_monthly is being conditioned on save_daily, whereas at the patch level it is not. While this is not presently problematic it could easily become so; At some point someone may want to re-factor the code to allow for certain monthly outputs which are not derived from daily means, at which point every situation like this will have to be checked.

The second thing to point out is that the additional conditions of c_alloc_flg and c13af, because they overlap with both save_daily and save_monthly as well as each other, require the addition of 6 conditionals, which provides a simple illustration of a point touched upon above; As variable types in the model increase, the number of conditionals required to deal with them increases combinatorially and nesting hierarchies become significantly more complicated. It is therefore preferable that conditional decision making be as centralized as possible, for the sake of both clarity and parsimony.

Both of these examples reflect a particular aspect of the model's data structures. They are not traversable. The adoption of traversable data structures would substantially reduce the number of lines any developer is required to add in creating a diagnostic variable _and_ facilitate centralized conditional evaluation. One way of accomplishing this is to create a hierarchy of sub-structures to which variables point, replacing the anonymous locations currently created via subroutines like allocate_patchtype. The implementation of these substructures need not necessarily use any more memory than the current (e.g. patchtype) variables; They may simply be _indexed_ locations for the values of those variables. Additionally, the localization of information about manipulating these variables may be accomplished by expanding the content and application of the already existent user defined type 'var_table'! As an illustration of this idea, please see the 'Proof of Concept' pages.


### Potential Use of OOP:
If ED were to be restructured in this way, other improvements in the clarity of the structure would be facilitated; In particular, the adoption of certain object oriented programming techniques, namely data encapsulation and the packaging of subroutines with the data on which they act would be relatively straightforward. This would add conceptual clarity because it would centralize certain data manipulations at the core of how ED functions and draw a clearer boundary between the book-keeping necessary to ED and the science being modelled.

The technique of 

### Resources, Links, Etc.
#### OOP in FTN03/08:
Two Portland Group articles illustrating some of the basic OOP features in Fortran, related discussion, and an article about updating fortran code. Mainline ED doesn't seem to have any of the problematic features, as noted above.
* http://www.pgroup.com/lit/articles/insider/v3n1a3.htm
* http://www.pgroup.com/lit/articles/insider/v3n2a2.htm
* http://fortranwiki.org/fortran/show/OOP+discussion
* http://fortranwiki.org/fortran/show/Modernizing+Old+Fortran

#### Compiler Status:
A bunch of information on the compatibility of new standard code with GNU compilers.
* http://gcc.gnu.org/wiki/Fortran2008Status
* http://gcc.gnu.org/wiki/Fortran2003Status
* https://gcc.gnu.org/onlinedocs/gfortran/Fortran-2008-status.html
* https://gcc.gnu.org/wiki/GFortran/News#GCC4.10
* http://fortranwiki.org/fortran/show/Fortran+2003+status
* http://fortranwiki.org/fortran/show/Fortran+2008+status

#### Background/Concepts:
A bunch of basic things to know about programming paradigms, i.e. useful background and food for thought on code structure.
* http://en.wikipedia.org/wiki/Iterators
* http://en.wikipedia.org/wiki/Unstructured_programming
* http://en.wikipedia.org/wiki/Structured_Programming
* http://en.wikipedia.org/wiki/Procedural_programming
* http://en.wikipedia.org/wiki/Object_Oriented_Programming