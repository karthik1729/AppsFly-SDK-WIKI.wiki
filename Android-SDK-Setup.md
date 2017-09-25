We are working on setting up our Nexus Repositories. Please download our AAR bundles to integrate our Android SDK.
# Here's how to integrate the Android SDK

### Step 1
#### Add jitpack.io maven repository:
	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}

### Step 2
#### Add Core Library as a gradle dependency
    compile 'com.github.appsflyio.appsfly-runtime-android:core:v0.0.8'

Core library has all the libraries to run Appsfly Plugins.

#### Add Microapp Library as a gradle dependency
    compile 'com.github.appsflyio.appsfly-runtime-android:micro-app:v0.0.8'

This library has the dependency on Core Library. This will enable MicroApps to fly into the user's context in the publisher application.

> Note: If MicroApps are not used in the publisher application, skip Step 2.

### Step 3

#### Add the dowloaded libraries as modules to the parent android project.

Add Core and MicroApp libraries individually as modules in the project structure.

Goto Project Structure -> Add module (+)


### Step 4

#### Add Dependencies to your main module's gradle file

    
    compile 'com.android.support:appcompat-v7:25.3.1'
    compile 'com.squareup.duktape:duktape-android:1.1.0'
    compile 'net.steamcrafted:materialiconlib:1.1.4'
    compile 'com.android.support:design:25.3.1'
    compile('io.socket:socket.io-client:0.8.3') {
        // excluding org.json which is provided by Android
        exclude group: 'org.json', module: 'json'
    }
    compile project(':core')
    compile project(':micro-app')

> Note: __**If any dependencies are already added to the project, be sure to exclude it from above.**__

> Note: Our Nexus repo will be setup soon for managing these dependencies.

### Step 5

#### Initialize runtime with MicroApp configurations

Override your Application/Activity3 Instance onCreate() method 

	@Override
	public void onCreate() {
		super.onCreate();
		String repoUrl = "REPO_URL"; // Current repo url is 'https://microapps.appsfly.io/executor/fetch-build'
		String microModuleId = "MICRO_MODULE_ID"; // MicroApp Id
		String associationKey = "YOUR_ASSOCIATION_KEY"; // Association key created on the dashboard

		ArrayList<AppsFlyClientConfig> appsFlyClientConfigs = new ArrayList<AppsFlyClientConfig>();
		AppsFlyClientConfig appsflyConfig = new AppsFlyClientConfig(microModuleId,  associationKey, repoUrl);
		appsFlyClientConfigs.add(appsflyConfig);
		AppsFlyProvider.getInstance().initialize(appsFlyClientConfigs, this);
	}

This will start the process of syncing Metadata required to run MicroApp in your application. 

> Note: **If you are using application class, do not forget to reference the class name in your manifest file.**
> Note: PROJECT_ID, MICROAPP_ID & ASSOCIATION_KEY can be obtained from MicroApp Service Provider.


### Step 6

#### Fly in MicroApp into context of user

To launch the MicroApp, run the following snippet where there is a call to action.

	AppsFlyProvider.getInstance().pushApp("MICRO_MODULE_ID", "ASSOCIATION_ID", "INTENT", new JSONObject()*{}*, context);

> Note: This will create an overlay activity showing the MicroApp.

___

# Data into and out of MicroApp

### To put data into the MicroApp:
    
    //Put user context data inside a JSONobject and pass it as intent data.
    JSONObject userContextData = new JSONObject();
    data.put(*key* , *value*);
    String intentString = "INTENT";
    AppsFlyProvider.getInstance().pushApp("MICRO_MODULE_ID", "ASSOCIATION_ID", intentString", userContextData, context);

### To retrieve data from the MicroApp:

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (resultCode == RESULT_OK && requestCode == AppsFlyProvider.REQUEST_CODE) {
            String dataStr = data.getStringExtra("result");
            JSONObject resultData;
            try {
                resultData = new JSONObject(dataStr);
            } catch (JSONException e) {
                e.printStackTrace();
            }
            //Get values from resultData with keys specified by the MicroApp Service Provider .
            Object value1 = result.get(*key1*);
            String value2 = result.getString(*key2*);
        }
    }
___

# Production release for Core/MicroApp SDK:

The SDK available for download in this integration documentation is in a sandbox environment. Contact the integrations@appsfly.io to get a production build.
