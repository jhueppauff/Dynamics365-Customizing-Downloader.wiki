* My Solution is not listed within the Select Dialog

  * Within the select Dialog you will only find Custom Unmanaged Solutions. Also some Microsoft System Solutions are filtered out by Default: ActivityFeedsCore, Basic, Active, System

* The Language always changes back to english on startup

  * At the moment there is no way to change the default language through the UI. Open the App.config and change the culture parameter. e.g.:
`<setting name="Culture" serializeAs="String">
        <value>de-de</value>
      </setting>`
