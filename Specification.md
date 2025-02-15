
In this section, all abstractions used in this service are explained.

# Tenant

Tenant groups together all other types of entities.
Entities defined under different Tenants do not see each other.

For most scenarios, one Tenant per environment is the correct approach.
However, if you think you need more than one, there is the possibility to create more.

# User

As the name suggests, User entity represents users of your system. Users belong to Tenants.

# Resource Server

Resource Server is an entity representing a resource, able to respond to resource requests.
Resource Server can be thought of as an API. It belongs to Tenants.

Usually, Resource Servers need to allow only limited access to their protected resources.
This is where authorization comes into picture. Access is granted only if provided API key
is assigned with permissions required by the Resource Server.

# Permission

Permissions are used during authorization process.
They belong to specific Resource Server, and they are assigned to API keys during key creation.
Permissions belong to Resource Servers.

# Template

Template is a set of rules for creating API Keys.
It defines things like key's prefix, maximum expiry period, or possible permissions.
Permissions defined for a Template may belong to different Resource Servers.
Templates belong to Tenants.

Templates have to be assigned to Users, in order for the Users to be able to use them.
A User may have several Templates assigned, each serving different purpose,
but only one of them can be used during API Key creation.

# API Key

API Key is a sequence of characters, used to gain access to protected resources.
It contains prefix, random sequence and checksum.
API Keys belong to Users.

API Key can be verified with dedicated endpoint.
Once the verification is successful, the endpoint returns information related to the API Key,
like: user ID, key's permissions, or expiry date.
