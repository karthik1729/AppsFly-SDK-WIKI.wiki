###Step 1
Download [AppsFlyIOSSDK-SimulatorRelease](https://s3.ap-south-1.amazonaws.com/appsfly-resources/AppsFlyIOSSDK-SimulatorRelease.zip) & [AppsFlyIOSSDK-DeviceRelease](https://s3.ap-south-1.amazonaws.com/appsfly-resources/AppsFlyIOSSDK-DeviceRelease.zip).

###Step 2
Integrate the dependencies of Core and MicroAppSDKs to your project.
Include the following system Frameworks along

	Webkit.framework
	JavascriptCore.framework
	CoreText.framework
	Security.framework

###Step 3
#### Initialize runtime with microApp configurations

Override your AppDelegate method 

	#import <CoreSDK/CoreSDK.h>

	@implementation AppDelegate
	
	#define APPSFLY_REPO @"http://s3-ap-southeast-1.amazonaws.com/repo.appsfly.io"
	#define PROJECT_ID @"PROJECT_ID"
	#define MICROAPP_ID @"MICROAPP_ID"
	#define APP_ASSOCIATION_KEY @"APP_ASSOCIATION_KEY"
	
	- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
	    AFClientConfig *config = [[AFClientConfig alloc] initWithProductId:PROJECT_ID
	                                                                 appId:MICROAPP_ID
	                                                        associationKey:APP_ASSOCIATION_KEY
	                                                            andRepoURL:APPSFLY_REPO];
	    NSArray *configs = @[config];
	    [[AFProvider sharedProvider] initializeConfigs:configs withCompletionHandler:^(BOOL completed) {}];
	    ....
	    return YES;
	}
	
	.....

> Note: This will start the process of syncing MicroApp Metadata required to run MicroApp in your application. PROJECT_ID, MICROAPP_ID & ASSOCICATION_KEY can be obtained from MicroApp Service Provider.


###Step 4
#### Fly in MicroApp into context of user

You can present the MicroApp by running the following snippet anywhere you want.

	[[AFProvider sharedProvider] presentAppWithAppId:APP_ID
	                                       associationId:ASSOCICATION_KEY
	                                        intentString:INTENT
	                                          intentData:INTENT_DATA
	                                  overViewController:controller
	                                          fullScreen:YES
	                                         andDelegate:self];

> Note: This step will create a overlay controller presenting the MicroApp.