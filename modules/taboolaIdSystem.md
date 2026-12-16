## Taboola User ID Submodule

For assistance setting up your module please contact us at [ps-team@taboola.com].

### Prebid Params

Individual params may be set for the Taboola Submodule.
```
pbjs.setConfig({
    userSync: {
        userIds: [{
            name: 'taboolaId',
        }]
    }
});
```
## Parameter Descriptions for the `userSync` Configuration Section
The below parameters apply only to the Taboola integration.

| Param under usersync.userIds[] | Scope | Type | Description                    | Example     |
| --- | --- | --- |--------------------------------|-------------|
| name | Required | String | ID of the module - `"taboolaId"` | `"taboola"` |
| params.shouldSkipSync | Optional | Boolean | Skip the call to Taboola's user-sync endpoint. Defaults to `true`; set `false` to let user-sync create an ID when none is on the page. | `false` |

## Data sent to bidders

The ID is sent as a `taboola.com` EID (`atype: 1`). Its uid carries `ext.is_generated`:

- `true` when Taboola's user-sync endpoint has just created the ID on this page. It describes the ID being sent, not the visitor: in a browser that blocks third-party cookies, user-sync cannot see the earlier Taboola cookie and creates a new ID, so a returning visitor's request carries `true`;
- `false` for any other ID: one that already existed (local storage, a Taboola cookie, `window.TRC`), or a user-sync answer that did not say the ID is new.

`true` is only possible with `params.shouldSkipSync: false`. User-sync answers asynchronously, so with the default `auctionDelay` of 0 the first auction on a page with no Taboola ID goes out without one; set `auctionDelay` above 0 for that auction to carry the newly created ID and `is_generated: true`.

 ## How to Use It
 ────────────────────────────────────────────────────────
 1. Make sure it’s included when you build Prebid:
   gulp build --modules=userId,taboolaIdSystem,[otherModules]
 2. In your Prebid config, enable the Taboola ID submodule:
```
   pbjs.setConfig({
        userSync: {
          userIds: [
            {
              name: 'taboolaId',
              storage: {                    //Optionally specify where to store the ID, e.g. cookies or localStorage
                 name: 'taboolaId',
                 type: 'html5', // or 'cookie' or 'html5&cookie'
                 expires: 365 // days
               }
            }
         ]
        }
  });
```
