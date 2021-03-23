On your application, a Provider is having a Catalog of the products he sells.

The DFC prototype will need to deal with this Catalog from an authenticated API call, in order to manipulate the data related to this Catalog.
So basically, you need to provide an API that will:

## Authorize an external request with [OIDC Authentication](OIDC-Authentication)

## Allow basic REST actions with [JSON-LD Authentication](JSON-LD-Data-Format)

## Configure your platform on DFC Prototype

Your Application details (name, endpoints, version) needs to be integrated to the DFC Prototype configuration. The file is reachable [here](https://simonlouvet.github.io/config-private/DFC-Proto/config.json) and you should ask to a DFC Administrator to add your Application details.

Then you can test it on http://185.25.192.252.
