CollegiateLinkOrg
===============

The CollegiateLinkOrg class contains the information and methods related to a single student organization.

Class CollegiateLinkOrg


* Class name: CollegiateLinkOrg
* Namespace: 





Properties
----------


### $_orgReference

    private mixed $_orgReference





* Visibility: **private**


### $_clinkObj

    private mixed $_clinkObj





* Visibility: **private**


Methods
-------


### __construct

    mixed CollegiateLinkOrg::__construct(String $orgReference, \CollegiateLink $clinkObj)





* Visibility: **public**


#### Arguments
* $orgReference **String** - &lt;p&gt;The reference string from the url to the organization&#039;s page.&lt;/p&gt;
* $clinkObj **[CollegiateLink](CollegiateLink.md)** - &lt;p&gt;The collegiateLink object that provides various resources.&lt;/p&gt;



### getMembers

    array<mixed,\CollegiateLinkPerson> CollegiateLinkOrg::getMembers(integer $startPage, integer $endPage)

getMembers returns an array of CollegiateLinkPersons.  Wraps the members list available to non-officers.



* Visibility: **public**


#### Arguments
* $startPage **integer** - &lt;p&gt;The first page of results to include.  Defaults to 1.&lt;/p&gt;
* $endPage **integer** - &lt;p&gt;The last page of results to include.  Defaults to 20; will not fetch more pages than there
are.&lt;/p&gt;



### getProspectiveMembers

    array<mixed,\CollegiateLinkProspectiveMember> CollegiateLinkOrg::getProspectiveMembers(integer $startPage, integer $endPage)

getProspectiveMembers returns an array of CollegiateLinkProspectiveMembers (which extends CollegiateLinkPerson)
who have requested joining the organization on CollegiateLink.



* Visibility: **public**


#### Arguments
* $startPage **integer**
* $endPage **integer**


