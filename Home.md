# Welcome to the TeslaPSModule wiki!

## 2015.06.11 Jon Newman

I just checked in the update which enables OAUTH. Previously this module used the Tesla REST API. However, just a few days after I checked it in, Tesla withdrew the REST API, and now only supports the OAUTH API. (I never saw an official announcement, but others have noticed the same thing.) I have some publicity for <https://github.com/JonnMsft/CType> queued up around 2015.06.15 which hopefully will mention TeslaPSModule, so I had to scramble to fix TeslaPSModule before then. This code isn't perfectly organized yet, and a few features are missing, mostly "Set-Tesla" commands which require additional values such as temperature settings.

That said, the big drawback right now is that the caller needs need to supply a ClientId and ClientSecret. Tesla doesn't have a supported way to get these for yourself, they have just issued secrets for their official and semi-official apps. I'm not going to tell you here how to get these, but if you contact me offline I can assist.

I borrowed the credential caching approach from <https://facebookpsmodule.codeplex.com>. I find this pretty convenient.

I owe Hans Jespersen big thanks for <https://github.com/hjespers/teslams> and his assistance with the OAUTH transition. I may adopt his approach to the ClientId/ClientSecret problem soon, but currently I am holding back.