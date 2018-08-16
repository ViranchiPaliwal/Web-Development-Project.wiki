# USER ROLES

## ROLE 1 : OWNER (alice\alice)
* When user login as owner he will be able to see two buttons on main page along with nav bar setup according to the owner functionality including Home, Profile, Post, MyPosting and MyInvites along with logout at right hand side corner which will be available for all logged in users.
* One of the button will be Add Property or nav bar post which will take owner to add property page where owner will provide property details at least for all mandatory fields including University list of more than 1900 university accross US.  
* Here two API getting consumed one is google autocomplete api to fetch location address along with Cloudinary a cloud api which will return token on clicking upload button and selecting a image. This token will be saved for later retrieval of images.
* When owner click submit on add property he will be taken to his property listing showing all property added by owner. The same will be available on clicking from either MyPosting in nav bar or Posted Propery on home screen.
* From this property listing page owner either can go to Edit page which will bring the last add property page in filled up editable mode form where owner can either make changes or delete the property. Or owner can click on view details page which will take owner to property details page.
* Property details page will display complete property info along with Invitation list. Invitation list displays all tenants interested in the particular property and wanted to contact owner for the same. Owner can view tenants profile via clicking on the provided link which take owner to view profile page of tenant which is in non editable 
mode.
* After viewing tenant profile owner come back to property details page and take informed decision whether he want to share his profile with tenant or not for communication. 
* Owner have action item either to accept or reject the tenant profile.
* Owner can also click on Profile nav tab and update profile picture and his details.
* Owner can also click on MyInvitations where all invitation across all his properties will be showcased with option to take action and view tenants profile.
* After owner added multiple properties now its time to discuss Tenant role.   


## ROLE 2 : TENANT (bob\bob)
* When user login as tenant the navbar get updated according to Tenant role including Home, Profile, Search and Wishlist.
* Two buttons will be available on screen including Search property and wishlist.
* Lets start with Search Property same as nav bar search on clicking it search screen will appear where tenant can input university near which he's looking for apartment. On selecting university list of all apartment posted by owners shows up.
* It will show details along with option for Tenant to add it in wishlist or view apartment in detail.
* If Tenant click on Add to wishlist and navigate to Wishlist from navbar he'll land up on his wishlist page. This same page will appear if Tenant click on Wishlist from his home screen.
* On this wishlist page Tenant can either remove property from wishlist or go to details of property.
* On clicking property details Tenant will land up on same page as Owner but with little different UI.
* Apart from property details Tenant have option to send an invitation to owner for the particular apartment. When tenant click click on send invitation status show up with status pending. If tenant click on not interested it take the invitation back.
* Once owner takes the decision it will be reflect on Tenant screen as Rejected or Approved. If approved tenant can see the link to owner profile to communicate further, which on clicking showcase all information of owner including contact and email address and this flow completes.

## ROLE # : ADMIN (admin\admin)
* When user login as admin role the homepage will be completely different from other roles.
* Admin home screen will show all user filtered on the basis of role i.e. Owner and Tenant
* For owner admin can edit\delete there profile, invites and their properties.
* For tenant admin can edit\delete there profile and their wishlists.
* Then all creation functionality is available. Create new user followed creation of wishlist, invites and properties.
* All user and domain object feasible CRUD operations have been implemented.

## ROLE 4 : ANONYMOUS
* If user not logged in application will offer him functionality to search properties via Search Property button on home page.  
