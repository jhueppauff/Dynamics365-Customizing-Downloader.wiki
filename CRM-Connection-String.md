### OnPremise AD with Windows Integrated Authentication
`AuthType=AD;Url=http://contoso:8080/Test;`

### OnPremise AD with User
`AuthType=AD;Url=http://contoso:8080/Test; Domain=CONTOSO; Username=jsmith; Password=passcode`

### Office 365
`AuthType=Office365;Username=jsmith@contoso.onmicrosoft.com; Password=passcode;Url=https://contoso.crm.dynamics.com`

### CRM Online OAuth
`AuthType=OAuth;Username=jsmith@contoso.onmicrosoft.com; Password=passcode;Url=https://contosotest.crm.dynamics.com;AppId=<GUID>;RedirectUri =app://<GUID>;TokenCacheStorePath =c:\MyTokenCache;LoginPrompt=Auto`

### CRM OnPremise OAuth
`AuthType=OAuth;Username=jsmith@contoso.onmicrosoft.com; Password=passcode;Url=https://contoso:8080/Test;AppId=<GUID>;RedirectUri=app://<GUID>;TokenCacheStorePath =c:\MyTokenCache;LoginPrompt=Auto`

### CRM IFD
`AuthType=IFD;Url=http://contoso:8080/Test; HomeRealmUri=https://server-1.server.com/adfs/services/trust/mex/;Domain=CONTOSO; Username=jsmith; Password=passcode`

## Timeout
To increase the Timeout for the Connection add `Timeout=<TimeInMinutes>` to the Connection String

e.g. `AuthType=AD;Url=http://contoso:8080/Test; Timeout=5`

MSDN Reference  https://msdn.microsoft.com/en-us/library/mt608573.aspx
