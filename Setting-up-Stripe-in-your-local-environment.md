This is a quick guide to help you set up Stripe on your local environment. First, a short background on how our Stripe integration works.

**What do we use Stripe for?**

Generally speaking, we use Stripe to process online payments. For OFN and shops, it means, that we never see or store real credit card information from customers. We work with encrypted representations of the required entities to make payments happen.

**How does it work?**

In a nutshell, there are two different Stripe-layers between the OFN users and credit institutions/banks:

i) a global Stripe account -> This corresponds to the Stripe account which will be set up at the OFN instance level; it will process payments relevant to all shops on the instance. There is one such account per instance.

ii) a merchant/shop Stripe account -> This corresponds to the account  OFN hubs and shops, which are able to receive payments from customers. There are several of such accounts per instance, one per shop.

To set up Stripe locally, you'll need to:

1. Log into https://dashboard.stripe.com/
2. Create at least two accounts, corresponding to i) and ii), mentioned above. For steps below, select the account you've designated to be your instance Stripe account (i).
3. Create/edit a local development file, something like `.env.development.local`. Changes on this file should not be tracked on git, it needs to be listed in `.gitignore`.
4. You'll need to add the keys: 

_Stripe Instance Keys_

`STRIPE_INSTANCE_PUBLISHABLE_KEY=pk_test_................ # This can be a test key or a live key`

`STRIPE_INSTANCE_SECRET_KEY=sk_test_.................... # This can be a test key or a live key`

You can find both keys under the section [API keys](https://dashboard.stripe.com/test/apikeys).

_Stripe Client ID_

`STRIPE_CLIENT_ID=ca_.................................... # This can be a development ID or a production ID`

This can be found under the section [Testing Stripe Connect](https://stripe.com/docs/connect/testing#creating-accounts).

_Stripe Endpoint Secret_

`STRIPE_ENDPOINT_SECRET=whsec_........................... # This can be a test endpoint secret`

This can be found under the section [Listen to Stripe events]( https://dashboard.stripe.com/webhooks); make sure you have the `Test mode` enabled. If no key is listed, you may need to create one, or retrieve a test-key by clicking the button `Test a Local Environment`, and retrieving it from the code (displayed on the right side).

5. After saving the file, you can run your local app, as usual with:

`bundle exec rails start`

and log-in as super admin.

6. Visit `/admin/stripe_connect_settings/edit`. A green box should appear, confirming the values set up in the previous step. Activate the checkbox to enable Stripe, and click update.

![image](https://github.com/openfoodfoundation/openfoodnetwork/assets/49817236/36755619-7390-4207-8135-edcf12241877)

Our Stripe-instance should now be set up. :tada:
We'll need to set up our local Stripe enterprise account.

7. Go to the settings of an enterprise with a shop profile, and select `Payment methods`. A `Connect with Stripe` button should appear:

![image](https://github.com/openfoodfoundation/openfoodnetwork/assets/49817236/61cdb74c-dac2-4697-97d3-d215b0cb9777)

8. Clicking it should ask for agreement, and then prompt you to select a Stripe account (other than the one used for the global instance) as the merchant account. Select `Test mode` and select the account you've designated before, for this purpose. Then, click, `Skip this step`.

9. You'll be redirected to a screen requesting you to set up a Stripe redirect URI:

![image](https://github.com/openfoodfoundation/openfoodnetwork/assets/49817236/e907724e-a310-4776-8350-cc8e6627a564)

10. To do so, visit your Stripe dashboard and select the account you've designated to be your global Stripe account (i). Visit the [Connect Settings](https://dashboard.stripe.com/test/settings/connect) section.

11. Scroll down and, under **Integration** > **Redirects**, click `+ Add URI`; add `http://0.0.0.0:3000/stripe/callbacks` (or `localhost` instead of `0.0.0.0:3000` if that's suitable for your local env)

12. Go back to the browser window, where the app is running, and repeat step 7. You should be able to see that your shop was successfully connected. :rocket: 

![image](https://github.com/openfoodfoundation/openfoodnetwork/assets/49817236/778d972f-a84c-496d-bb0c-89e461159997)

13. Finally: try it out. Open a shop, with some products, associated to that hub, and place some orders. You should be able to see payments on your Stripe Dashboard - you'll need to select the shop account (ii) under the [Payments section](https://dashboard.stripe.com/test/payments).
 
Further info and a WIP: a sequence diagram representing our Stripe integration on OFN.
