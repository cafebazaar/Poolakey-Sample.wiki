# Step 1: Add Dependencies
Add the required dependencies for the [Poolakey SDK](https://github.com/cafebazaar/Poolakey) to your build.gradle file:
```gradle
dependencies {
    implementation "com.github.cafebazaar.Poolakey:poolakey:[latest_version]"
}
```
You also need to add jitpack as a maven repository to your project:
```gradle
repositories {
    google()
    mavenCentral()
    maven { url 'https://jitpack.io' }
}
```

# Step 2: Setup RSA Public Key
Create a configuration file or define a constant to store your RSA public key and product SKUs. For instance:

```java
public class Configurations {
    public static final String RSA_KEY = "YOUR_RSA_PUBLIC_KEY";
    public static final String PRODUCT_ID_1 = "sku_p1";
    ...
}
```

# Step 3: Create a Connection to Poolakey
Set up the payment and connection objects in the onCreate of your Activity:
```java
private Payment payment;
private Connection paymentConnection;

@Override
protected void onCreate(@Nullable Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    ...

    SecurityCheck securityCheck = new SecurityCheck.Enable(Configurations.RSA_KEY);
    PaymentConfiguration paymentConfig = new PaymentConfiguration(securityCheck);
    payment = new Payment(this, paymentConfig);

    paymentConnection = payment.connect(connectionCallback -> {
        connectionCallback.connectionSucceed(() -> {
            updateStatus("Connected");
            return Unit.INSTANCE;
        });
        connectionCallback.connectionFailed(throwable -> {
            updateStatus("Failed: " + throwable.getMessage());
            return Unit.INSTANCE;
        });
        connectionCallback.disconnected(() -> {
            updateStatus("Disconnected");
            return Unit.INSTANCE;
        });
        return Unit.INSTANCE;
    });
}

private void updateStatus(String status) {
    Log.d("In-App-Billing-Bazaar", "New Status: " + status);
}
```

Disconnect from the payment service when the activity is destroyed to avoid resource leaks:
```java
@Override
public void onDestroy() {
    paymentConnection.disconnect();
    super.onDestroy();
}
```

# Step 4: Implement Product Purchase Flow

Add logic to initiate a purchase when specific product purchase buttons are clicked:
```java
public void onClickPurchaseProduct1() {
    purchase(new PurchaseRequest(Configurations.PRODUCT_ID_1, "SKU_P1", null));
}
```

```java
private void purchase(PurchaseRequest request) {
    payment.purchaseProduct(getActivityResultRegistry(), request, purchaseCallback -> {
        purchaseCallback.purchaseFlowBegan(() -> {
            updateStatus("Purchase Began");
            return Unit.INSTANCE;
        });
        purchaseCallback.failedToBeginFlow(throwable -> {
            updateStatus("Failed to Begin: " + throwable.getMessage());
            return Unit.INSTANCE;
        });
        purchaseCallback.purchaseSucceed(purchaseEntity -> {
            updateStatus("Purchase Succeed: " + purchaseEntity.getPayload());
            consume(purchaseEntity.getPurchaseToken(), purchaseEntity.getPayload());
            return Unit.INSTANCE;
        });
        purchaseCallback.purchaseCanceled(() -> {
            updateStatus("Purchase Canceled");
            return Unit.INSTANCE;
        });
        purchaseCallback.purchaseFailed(throwable -> {
            updateStatus("Purchase Failed: " + throwable.getMessage());
            return Unit.INSTANCE;
        });
        return Unit.INSTANCE;
    });
}
```

# Step 5: Consume Products
For consumable products, implement the consume method (if required):

```java
private void consume(String purchaseToken, String payload) {
    payment.consumeProduct(purchaseToken, consumeCallback -> {
        consumeCallback.consumeSucceed(() -> {
            updateStatus(payload + " Consume Succeed");
            // Grant the purchased item to the user
            return Unit.INSTANCE;
        });
        consumeCallback.consumeFailed(throwable -> {
            updateStatus(payload + " Consume Failed: " + throwable.getMessage());
            return Unit.INSTANCE;
        });
        return Unit.INSTANCE;
    });
}
```

### When to Use Consumable Products
* Use consumable products when users are expected to purchase the same item multiple times over the course of app usage.
* Do not use consumable products for items or features that should persist across sessions or devices (e.g., subscriptions or premium content).

# That's It!
You’ve now successfully integrated Cafe Bazaar's In-App Billing SDK into your Android app using Java.

**Important:** Ensure that the [Cafe Bazaar application](https://cafebazaar.ir/pre-install?l=en) is installed on your device. The SDK communicates with the Cafe Bazaar app to process purchases, so it’s required for testing and using in-app billing features.