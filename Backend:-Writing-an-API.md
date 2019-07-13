# Implementing a new API
Backend APIs are written in Javascript and saved to the following path

`backend/apps/<your app name>/apis/<your API name>.js`

The template for a new API is documented below

```
exports.doService = async function(jsonReq) {

    //... <your code goes here> ...

}
```

The input and output to the API are parsed Javascript objects, not JSON text. `jsonReq` is a Javascript object which contains the parsed incoming JSON object and it is expected that the `doService` function will return back a response Javascript object, which will be returned as the result.

It is customary to return a status variable inside the response object, called `result` which is `true` if the API call succeeded and `false` otherwise. 

Example of an API which reads the directory listing for a given path inside the CMS root of Webscrolls

```
const API_CONSTANTS = require(`${__dirname}/lib/constants.js`);
const path = require("path");
const readdirAsync = require("util").promisify(require("fs").readdir);

exports.doService = async jsonReq => {
    if (!validateRequest(jsonReq)) {LOG.error("Validation failure."); return CONSTANTS.FALSE_RESULT;}
    
    let cmsPath = path.resolve(`${API_CONSTANTS.CMS_ROOT}/${jsonReq.q}`);
	LOG.debug(`Got dir listing request for path: ${cmsPath}`);

    try { return {result: true, files: await readdirAsync(cmsPath)}; } 
    catch (err) {return CONSTANTS.FALSE_RESULT;}
}

const validateRequest = jsonReq => (jsonReq && jsonReq.q);
```

## LOG and CONSTANTS
The global variables [LOG](https://github.com/TekMonksGitHub/webscrolls/wiki/Backend:-Logging) and [CONSTANTS](https://github.com/TekMonksGitHub/webscrolls/wiki/Backend:-Constants) are available to every API. These are defined on their own Wiki pages. 

## Registering the API
Once the API has been coded it should be registered in the `apiregistry.json` file so that the framework is aware of it, and how it can be called.

The path to the API registry file is `backend/apps/<your app name>/conf/apiregistry.json`. This file is read by the framework when routing API calls.

The format of the file is

`"<http routing path to your API>" : "<relative path to the API file>?encrypted=<true|false>&get=<true|false>&key=<api key>"`

An example `apiregistry.json` file is documented below
```
{
    "/apps/webscrolls/cmsdirlisting" : "/apis/cmsdirlisting.js?get=true",
    "/apps/webscrolls/getTrades" : "/services/getTrades.js?encrypted=true&get=false&key=fjkw79842ufn4289udej2348"
}
```

## HTTP Methods - GET or POST
Currently, the APIs can support `HTTP GET` or `POST` methods. If the `get` is set to true, then it is treated as a `GET` API, else a `POST` API.

## API Encryption and Keys
If encryption is used, then the JSON payload of the API request and response are sent encrypted. The encryption algorithm and keys are defined in the file `backend/apps/server/conf/crypt.json`. The server will automatically decrypt the incoming message and encrypt the response using the settings and keys defined in the `crypt.json` file, if `encrypt` is set to `true`.

Default `backend/apps/server/conf/crypt.json` is illustrated below
```
{
    "key":"21887als2141rwq294938jwkj3029rqsnj",
    "crypt_algo":"aes-256-ctr"
}
```

If API keys are defined, then the client calling the API must include a variable `org_monkshu_apikey` inside the incoming JSON request and set its value to the same key as the one defined inside the API registry. This key will be validated by the framework automatically if the API registry declares it. 

## Supporting multiple API clients from different organizations
The same API can be exposed at different routing paths and different API keys for different clients in the API registry. 