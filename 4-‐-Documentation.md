# Authentication
Azure EntraID handles authentication within the app. LoginScreen.tsx contains the code for the OAuth2.0 login. Most of that code is a black box to me, but the end result is a token that allows access to the rest of Azure's resources. Any user in the tenant can log in if they have a username and password. Ideally, the whole Azure tenant we have created would be replicated within the Academy's tenant, so that cadets can log in with .edu addresses.

# Database