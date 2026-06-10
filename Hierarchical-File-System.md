## CMIS‑Native Products With High Spec Compliance and Low Mapping Complexity

### Which commercial or non‑commercial products besides Alfresco have a native CMIS implementation with high spec compliance and low mapping complexity?

#### Nuxeo Platform
Nuxeo provides a fully native CMIS implementation. CMIS is treated as a first‑class API, and the internal content model—documents, facets, and schemas—maps cleanly to CMIS types and secondary types. The schema‑driven architecture aligns naturally with CMIS, resulting in high compliance and low mapping complexity.

#### OpenText Content Server (formerly Livelink)
OpenText Content Server includes a native CMIS interface built directly on top of its modern REST architecture. Its node‑based metadata model maps well to CMIS objects, and its CMIS support is more straightforward than older ECM systems. This gives it high CMIS compliance and relatively low mapping complexity.

#### KnowledgeTree (legacy, open source)
KnowledgeTree, although discontinued, offered one of the earliest native CMIS implementations. Its internal content model was intentionally aligned with CMIS during its final development cycles, resulting in high compliance for its era and low mapping complexity.

#### OpenKM (commercial + open source)
OpenKM includes a native CMIS interface integrated directly into the repository. Its simple node‑based model maps naturally to CMIS objects, and it supports core CMIS features with high compliance and low mapping complexity. It remains one of the more straightforward CMIS‑native systems still maintained.

### What CMIS‑readiness questions should you ask any vendor?
- Does the platform fully support CMIS 1.1, including browser binding, JSON responses, and secondary types?
- How closely does the internal content model map to CMIS object types, properties, and relationships?
- Are CMIS queries (CMIS‑QL) optimized for large repositories, and does the vendor publish performance benchmarks?
- Does the CMIS layer expose all versioning operations, including check‑in, check‑out, and version labels?
- How does the platform handle CMIS ACLs, and how do they map to the vendor's native permission model?
- Are renditions consistently exposed through CMIS for all document types?
- Does the platform support CMIS change logs, and how are they implemented internally?
- Is the CMIS implementation used internally by the vendor's own components, or only exposed externally?
- Does the vendor provide automated compliance testing using the CMIS TCK (Technology Compatibility Kit)?
- What is the vendor's roadmap for CMIS support, maintenance, and long‑term compatibility?

## Virtual File Systems
* https://docs.ipfs.io/
* https://ss64.com/nt/syntax-variables.html
* http://www.drdobbs.com/architecture-and-design/object-file-formats/184410191
* https://en.wikibooks.org/wiki/Guide_to_Unix/Explanations/Filesystems_and_Swap
* https://www.microsoft.com/en-us/wdsi/help/folder-variables
* https://msdn.microsoft.com/en-us/library/windows/desktop/dd378457(v=vs.85).aspx
* https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard
* https://www.systutorials.com/docs/linux/man/7-hier/
* https://www.syntricate.com/files/Windows%20Directory%20Structures.pdf
* https://wiki.apache.org/commons/VfsCapabilitiesMatrix

## CMIS
* http://camel.apache.org/enterprise-integration-patterns.html
* https://greenbytes.de/tech/webdav/rfc4316.html
* https://www.opentext.com/file_source/OpenText/en_US/PDF/opentext-whitepaper-opentext-process-suite-platform-architecture-en.pdf
* https://www.opentext.com/file_source/OpenText/en_US/PDF/opentext-ovum-decision-matrix-selecting-ecm-solution.pdf
* https://svn.apache.org/repos/asf/jackrabbit/oak/trunk/oak-examples/standalone/README.md
* https://help.adobe.com/en_US/AdobeDrive/5.0/CMIS_Connector_TechNote.pdf
* https://helpx.adobe.com/drive/release-note/drive-cc-version-50-release.html
* https://www.nuxeo.com/blog/nuxeo-drive-and-file-permissions/
* https://superuser.com/questions/365906/dropbox-like-client-for-cmis
* https://www.linkedin.com/pulse/20140623221401-1805666-webdav-connector-for-documentum
* https://www.slideshare.net/JonathanBeardsley/whats-new-in-the-opentext-ecosystem-products-for-ep2-75550815
* http://blogs.adobe.com/cssdk/2013/08/adobe-drive-five-is-alive.html
* https://support.accessdata.com/hc/en-us/articles/215345267-Testing-CMIS-repository-connections-with-OpenCMIS-Workbench
* https://documentation.opencms.org/opencms-documentation/more-opencms-features/mounting-the-vfs/cmis/
* https://docs.oasis-open.org/cmis/CMIS/v1.1/os/schema/
* https://code.google.com/archive/p/pubflex/
* https://code.google.com/archive/p/cmis-phplib/
* http://jackrabbit.apache.org/jcr/components/jackrabbit-webdav-library.html
* https://stackoverflow.com/questions/49557340/whats-the-difference-between-apache-jackrabbit-and-jackrabbit-oak
* https://robferguson.org/blog/2017/03/23/getting-started-with-apache-sling/
* https://doc.nuxeo.com/nxdoc/webdav/
* https://www.emc.com/collateral/white-papers/h12233-wp-design-and-publishing-workflows-with-elvis-dam.pdf
* https://www.laserfiche.com/support/webhelp/Laserfiche/10/en-us/administration/Default.htm#../Subsystems/LFAdmin/Content/WebDAV_Configuration.htm
* https://docs.vmware.com/en/VMware-AirWatch/9.3/AirWatch%20Content%20Gateway%20Guide%20for%20Windows%20v9_3.pdf
* https://docs.aws.amazon.com/storagegateway/latest/userguide/Requirements.html
* https://www.ziaconsulting.com/wp-content/uploads/2017/07/ECM-Migration-Whitepaper.pdf


## Recursion
* https://rosettacode.org/wiki/Walk_a_directory/Recursively
* https://code.adonline.id.au/folder-file-browser-dialogues-powershell/
* https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/file-system/how-to-iterate-through-a-directory-tree
* https://www.dotnetperls.com/recursive-file-list

## Streams to File Redirection
* https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_redirection?view=powershell-6
* https://ss64.com/nt/syntax-redirection.html
* https://ss64.com/bash/syntax-redirection.html

## Sequential Execution
* https://bashitout.com/2013/05/18/Ampersands-on-the-command-line.html
* https://docstore.mik.ua/orelly/unix3/upt/ch28_17.htm