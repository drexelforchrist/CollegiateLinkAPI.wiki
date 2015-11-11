CollegiateLinkProspectiveMember
===============






* Class name: CollegiateLinkProspectiveMember
* Namespace: 
* Parent class: [CollegiateLinkPerson](CollegiateLinkPerson.md)





Properties
----------


### $RelationshipId

    private mixed $RelationshipId





* Visibility: **private**


### $RequestDate

    private mixed $RequestDate





* Visibility: **private**


### $__RequestVerificationToken

    private mixed $__RequestVerificationToken = null





* Visibility: **private**


### $_orgReference

    private mixed $_orgReference





* Visibility: **private**


### $__hasLoadedMemberCard

    private mixed $__hasLoadedMemberCard = false





* Visibility: **private**


### $_clinkObj

    protected mixed $_clinkObj





* Visibility: **protected**


### $CommunityMemberId

    private mixed $CommunityMemberId





* Visibility: **private**


### $CommunityMemberName

    private mixed $CommunityMemberName = null





* Visibility: **private**


### $CommunityMemberProfilePicture

    private mixed $CommunityMemberProfilePicture = null





* Visibility: **private**


### $HasPicture

    private mixed $HasPicture = null





* Visibility: **private**


### $ExternalWebsite

    private mixed $ExternalWebsite = null





* Visibility: **private**


### $FacebookProfile

    private mixed $FacebookProfile = null





* Visibility: **private**


### $TwitterPage

    private mixed $TwitterPage = null





* Visibility: **private**


### $GooglePlusProfile

    private mixed $GooglePlusProfile = null





* Visibility: **private**


### $LinkedInProfile

    private mixed $LinkedInProfile = null





* Visibility: **private**


### $emailAddresses

    private mixed $emailAddresses = array()





* Visibility: **private**


### $preferredEmailAddress

    private mixed $preferredEmailAddress = null





* Visibility: **private**


Methods
-------


### __construct

    mixed CollegiateLinkPerson::__construct($idOrArray, $clinkObj)





* Visibility: **public**
* This method is defined by [CollegiateLinkPerson](CollegiateLinkPerson.md)


#### Arguments
* $idOrArray **mixed**
* $clinkObj **mixed**



### approveMember

    mixed CollegiateLinkProspectiveMember::approveMember()





* Visibility: **public**




### denyMember

    mixed CollegiateLinkProspectiveMember::denyMember()





* Visibility: **public**




### approveOrDenyMember

    mixed CollegiateLinkProspectiveMember::approveOrDenyMember($approve)





* Visibility: **private**


#### Arguments
* $approve **mixed**



### __get

    mixed CollegiateLinkPerson::__get($name)





* Visibility: **public**
* This method is defined by [CollegiateLinkPerson](CollegiateLinkPerson.md)


#### Arguments
* $name **mixed**



### loadMemberCard

    mixed CollegiateLinkPerson::loadMemberCard()





* Visibility: **protected**
* This method is defined by [CollegiateLinkPerson](CollegiateLinkPerson.md)




### getEmailAddr

    mixed CollegiateLinkPerson::getEmailAddr()





* Visibility: **public**
* This method is defined by [CollegiateLinkPerson](CollegiateLinkPerson.md)




### getFullName

    mixed CollegiateLinkPerson::getFullName()





* Visibility: **public**
* This method is defined by [CollegiateLinkPerson](CollegiateLinkPerson.md)




### getLargeProfilePicture

    mixed CollegiateLinkPerson::getLargeProfilePicture()





* Visibility: **public**
* This method is defined by [CollegiateLinkPerson](CollegiateLinkPerson.md)



