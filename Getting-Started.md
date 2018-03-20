Welcome to the Nanorep-ConversationSDK wiki!

The steps for getting started is the following:

1. Configuring the app build.gradle file
```
apply plugin: 'com.android.application'

android {
    compileSdkVersion 26
    defaultConfig {
        applicationId "pablorovelo.com.conversation"
        minSdkVersion 27
        targetSdkVersion 26
        versionCode 1
        versionName "1.0"
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}

dependencies {
    implementation fileTree(dir: 'libs', include: ['*.jar'])
    implementation 'com.android.support:appcompat-v7:26.1.0'
    implementation 'com.android.support.constraint:constraint-layout:1.0.2'
    testImplementation 'junit:junit:4.12'
    androidTestImplementation 'com.android.support.test:runner:1.0.1'
    androidTestImplementation 'com.android.support.test.espresso:espresso-core:3.0.1'
    implementation 'com.nanorep.conversation:ui:1.5.1'
}
```
2. Initializing Conversation

In the Main Activity, 
```
private static final String ACCOUNT_NAME = "xxx";                                                              
private static final String API_KEY = "xxx";                                  
private static final String KNOWLEDGE_BASE = "xxx";                                              
private static final String SERVER = "xxx";                                                      
private static final String NULLABLE_MAP_OF_CONTEXTS = null;                                                   
                                                                                                               
NRAccount  nrAccount = new NRAccount(ACCOUNT_NAME, API_KEY, KNOWLEDGE_BASE, SERVER, NULLABLE_MAP_OF_CONTEXTS); 
```


```
private void initializeConversation() {                                                                                 
    NanoRep.initializeConversation(nrAccount, mConversation, new ConversationListener() {                               
        @Override                                                                                                       
        public void onConversationIdUpdated(String conversationId) {                                                    
                                                                                                                        
        }                                                                                                               
                                                                                                                        
        @Override                                                                                                       
        public void onConversationTermination(Conversation conversation) {                                              
                                                                                                                        
        }                                                                                                               
                                                                                                                        
        @Override                                                                                                       
        public void onMissingEntities(StatementResponse response, NRConversationEngine.MissingEntitiesHandler handler) {
                                                                                                                        
        }                                                                                                               
                                                                                                                        
        @Override                                                                                                       
        public void handlePersonalInformation(String methodName, NRPrivateInfo privateInfo) {                           
                                                                                                                        
        }                                                                                                               
                                                                                                                        
        @Override                                                                                                       
        public void onError(@NotNull NRError error) {                                                                   
                                                                                                                        
        }                                                                                                               
                                                                                                                        
        @Override                                                                                                       
        public void onInitializeChatHandover() {                                                                        
                                                                                                                        
        }                                                                                                               
                                                                                                                        
        @Override                                                                                                       
        public void onChatHandoverInput(String input) {                                                                 
                                                                                                                        
        }                                                                                                               
                                                                                                                        
        @Override                                                                                                       
        public void onPhoneNumberNavigation(String phoneNumber) {                                                       
                                                                                                                        
        }                                                                                                               
                                                                                                                        
        @Override                                                                                                       
        public boolean onUrlNavigation(String url) {                                                                    
            return false;                                                                                               
        }                                                                                                               
                                                                                                                        
        @Override                                                                                                       
        public void onInAppNavigation(String navTo) {                                                                   
                                                                                                                        
        }                                                                                                               
    });                                                                                                                 
}                                                                                                                                                                                                                                     
```

