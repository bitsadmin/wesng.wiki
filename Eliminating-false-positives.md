From its inception there have been challenges with the false positives that were reported by WES-NG. This is because of the frequently incomplete information that is provided by Microsoft regarding the KBs and mainly on which which patch supersedes other patches. More information about this topic [here](https://github.com/bitsadmin/wesng/wiki/False-positives-investigation).

This page is written to investigate the output of WES-NG and greatly reduce the number of false positives by performing some investigation. As an example we will use [issue #17](https://github.com/bitsadmin/wesng/issues/17) from Michael which systeminfo.txt file is available [here](https://github.com/bitsadmin/wesng/blob/master/validation/systeminfos/falsepositives/10_1803_x64_enterprise_es-ar_20190307_systeminfo.txt).

When executing wes.py with this systeminfo.txt file, 'Windows 10 Version 1803 for x64-based Systems' is correctly identified and also all patches are correctly extracted from tye systeminfo output: `KB4456655, KB4465663, KB4477029, KB4477137, KB4480979, KB4487029`. According to Michael the system is up-to-date having all patches installed to date. However, wes.py reports the following: `[+] Done. Displaying 97 of the 97 vulnerabilities found.`

97 vulnerabilities found on a fully patched system!? How is that possible... Let's check the summary wes.py provides.
```
[+] Missing patches: 4
    - KB4487017: patches 56 vulnerabilities
    - KB4345421: patches 39 vulnerabilities
    - KB4487038: patches 1 vulnerabilty
    - KB4485449: patches 1 vulnerabilty
```

Four patches are missing from which two patch a serious number of vulnerabilities.

Using the [Microsoft Update Catalog](https://www.catalog.update.microsoft.com/) we perform some deeper investigation. Let's start with KB4487017 which patches 56 vulnerabilities. If we search the Microsoft Update Catalog, a couple of results are returned, including the following line which matches Michael's Operating System and architecuture: `2019-02 Cumulative Update for Windows 10 Version 1803 for x64-based Systems (KB4487017)`. We click the [result](https://www.catalog.update.microsoft.com/ScopedViewInline.aspx?updateid=79e70bc9-237e-4486-9ac8-dd8a85880a4e) and navigate to the Package Details tab. In this tab both the update that replaces this update is listed and a list of the updates that have been replaced (superseded) by this update.

If we take a closer look at the patch which has superseded KB4487017, we notice that this patch is `KB4487029`, and if we scroll up to the list of patches from systeminfo, it actually shows this patch! This means we caught a false positive and can safely ignore this result, eliminating 56 vulnerabilities. From [version 0.94](https://github.com/bitsadmin/wesng/blob/master/CHANGELOG.md) wes.py includes a feature to manually specify patches that can be ignored. The commandline is as follows: `wes.py systeminfo.txt -p KB4487029`.

This process can be repeated for `KB4345421` (`wes.py systeminfo.txt -p KB4487029 KB4345421`) which attributes for another 39 false positives and now we are left with only 2 remaining vulnerabilities.

At this moment I haven't yet looked into those, but once I did, this page will be complemented :-)