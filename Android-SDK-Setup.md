We are still working on setting up our Nexus Repositories. Please download our AAR bundles to integrate our SDK.


###Step 1
Download [AppsFlyCore.AAR](https://s3.ap-south-1.amazonaws.com/appsfly-resources/core-nightly-release.0.01.aar)

Core is library have all the libraries to run Appsfly Plugins.


###Step 2
Download [AppsFlyMicroApps.AAR](https://s3.ap-south-1.amazonaws.com/appsfly-resources/microapps-nightly-release.0.01.aar)

This library has the dependency on Core Library. This will enable developer to fly in MicroApps into the user's context of his application.

> Note: if you are not gonna use MicroApps in your application you can skip Step 2.


###Step 3
Override your Application Instance's 

	@Override
	public void onCreate() {
		super.onCreate();
		String repoUrl = "http://s3-ap-southeast-1.amazonaws.com/repo.appsfly.io";
		ArrayList<AppsFlyClientConfig> appsFlyClientConfigs = new ArrayList<AppsFlyClientConfig>();
		AppsFlyClientConfig appsflyConfig = new AppsFlyClientConfig("57b9ff416603cb0f006419fb","57bc867d2f98830f00cae2a2",  "5b471b2f-92c2-4017-b312-fd3fdf4b4cbc", repoUrl);
		appsFlyClientConfigs.add(appsflyConfig);
		AppsFlyProvider.getInstance().initialize(appsFlyClientConfigs, this);
	}

> Note: 'http://s3-ap-southeast-1.amazonaws.com/repo.appsfly.io' is our current AppsFly repository URL.





