- Login the Azure account 
- More services
- go to All services -> Resource groups
- Look for your Resource groups
- Look for your application service name
- Configuration -> use the filter at the `Application settings` look for `IOTRMS_COSMOS_ACCOUNT` and `IOTRMS_COSMOS_KEY` 
- set the values inside `launchSettings.json`
```c#
"profiles": {
...
"IotRmsWeb": {
...
"environmentVariables" : {
  ...
  "IOTRMS_COSMOS_ACCOUNT": "https://...",
  "IOTRMS_COSMOS_KEY": "ofjwaofjaopgoaenvpovea...",
}
```