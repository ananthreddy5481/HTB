
# AD

AD is a shared directory service for the windows environment that helps to share files between windows users, groups, system devices etc.

it gives access to read to all the users in the domain regardless of their privileges. - **this helps for unprivileged user account to
enumerate easily**.

## AD DS (Active Directory Domain services)
provides the methods for storing directory data like user accounts, passwords and making this data available to network users and administrators.

<img width="892" height="499" alt="Screenshot 2026-12-02 at 17 57 16" src="https://github.com/user-attachments/assets/2d7cf338-37e0-453b-a41a-fe64631d1e62" />

## Domain
A Domain in Active Directory is a logical administrative boundary that contains a collection of users, computers, groups, and other
resources whose identities and access are centrally managed through Active Directory Domain Services.

## Forest 
Domain hierarchal structure where one domain can have many sub domains and continue that hierarchy.

## Domain Controller
A Domain Controller (DC) is a Windows Server machine that runs Active Directory Domain Services (AD DS).

users and administrators are created inside the domain. and outside users need to authenticate themselves to login.

AD database will store the users information.

The Domain Controller validates the authentication of users and computers that attempt to authenticate using domain accounts.

All users and DC in AD have an associated LDAP name that can be used when performing LDAP queries.

## Object 
Object is any entity that is represented and stored as an entry in the Active Directory database. everything that we see here is an object.
users are objects, systems are objects, Printers are objects.
database that stores Active Directory objects.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/a84652c1-ba25-42c4-a742-0f9bbc74d652" />



## GUID - Globally Unique Identifier
GUIDs are used by AD to identify objects internally. 128 bit unique value assigned to object when it is created. it is unique to every object when it is created in the schema.

ObjectGUID - attribute that stores that GUID value of a object.

## OU
An Organizational Unit (OU) is a container used to organize Active Directory objects into logical categories.

##  Distinguished Name (DN) 
describes the address or how to identify the path of the object in domain.

example :: cn=bjones, ou=IT, ou=Employees, dc=inlanefreight, dc=local 
cn - common name ou - organisational unit dc - domain component 
