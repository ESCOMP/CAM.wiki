### Workflow which delineates the separation of duties between Harvard and NCAR in maintaining the GEOS-Chem external library in CAM

1. If NCAR encounters a breaking change:
   1. NCAR will open an issue on GEOS-Chem GitHub using label “CESM” 
   1. If NCAR knows a fix:
      1. Develop fix
      1. Test on derecho
      1. Create a PR targeting GEOS-Chem GitHub organization repo branch “cesm/release” using label “CESM”
   1. If NCAR does not easily see a fix:
      1. Harvard will work with NCAR to develop the fix via GitHub issue discussion 
      1. Who tests on derecho will be determined on a case-by-case basis. For example, if the issue is a typo or similarly small problem that Harvard can provide the solution for on the GitHub issue, then NCAR can implement and resume their testing already in progress.
   1. Harvard reviews, merges, and provides a hash to use in CAM via a PR into ESCOMP/CAM
1. If an urgent science bug is identified by the GEOS-Chem community
   1. Harvard will open an issue in ESCOMP/CAM describing the bug
   1. Either Harvard or the bug reporter will develop a fix and make a PR
   1. If fix is urgent:
      1. Harvard will review and merge PR into "cesm/release" and test on derecho
      1. Harvard will give NCAR the new hash via a PR into ESCOMP/CAM
   1. If fix can wait weeks to months:
      1. Update will be brought in with next version release (see #5)
1. If a science bug is identified by someone at NCAR
   1. NCAR will open an issue on GEOS-Chem GitHub with label “CESM” 
   1. Will discuss on GitHub:
      1. If the fix is urgent or can wait for next GEOS-Chem release
      1. Who will develop a fix, test, and create PR
   1. If fix is urgent:
      1. Harvard will review and merge PR into "cesm/release" and test on derecho
      1. Harvard will give NCAR the new _hash_ via a PR into ESCOMP/CAM
   1. If fix can wait weeks to months:
      1. Update will be brought in with next version release (see #5)
1. For each new GEOS-Chem version we would like to bring into CAM:
   1. Harvard will open an issue in ESCOMP/CAM announcing the new GEOS-Chem version
   1. Harvard will make the updates using latest cam_development
   1. Harvard will test on derecho
   1. Harvard will give NCAR the new tag via a PR into ESCOMP/CAM


__**Notes on externals:**__
1. CAM will use official release tags as much as possible
1. Urgent bug fixes will go into GEOS-Chem branch "cesm/release" and hash provided to NCAR
