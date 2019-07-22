To create a Google Maps API Key:

1) Follow instructions at https://developers.google.com/maps/documentation/javascript/get-api-key
- Choose "HTTP referrers (web sites)"
- Add those URLs to the list:
  - victorb.fr/* 
  - *.victorb.fr/* 

To make sure you are not going to be charged for the API usage, you can set a quota.
See [Manage your cost of use](https://developers.google.com/maps/documentation/javascript/usage-and-billing#set-caps)
- Go to the [quota page](https://console.cloud.google.com/project/_/apiui/apiview/maps_backend/quotas) and set a daily quota of 1000 per day.

--

Once the setup is done and you sent me the API you can integrate visugps on your site via an iframe:

```
<iframe width=... height=... frameborder="0" allowfullscreen="" src="http://victorb.fr/visugps/visugps.html?track=http://<your site.com>/files/track.igc"></iframe>
```