> [!IMPORTANT]
> **TODO:** Add section about configuring ZeroTier

This guide will cover how to set up and configure the remote dashboard on a fresh AWS instance, as well as making any required modifications to the existing codebase.

**Prerequisites:**
- An [AWS](https://aws.amazon.com/) account
- Access to the JACart Github organization

# Need Help?

This documentation was written after the remote dashboard was developed and hosted. It could be the case that you may encounter issues during setup that were not mentioned here.

If you are having difficulties, feel free to reach out to Barrett Crusse (cvillebear+jacart-help@gmail.com).

# AWS Setup

To begin, log into the AWS account that the remote server will be associated with.

## Configuring an Instance

[Create an instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) to host the server on.

- The existing instance uses `Amazon Linux 2023 kernel-6.1`. It's recommended to use this as well, but any Linux-based AMI should work.
- For the current purposes of the remote dashboard, a `t2.micro` instance is more than enough.
- All other settings can be left at their default values

After creating the instance, make sure you allocate an Elastic IP address for the newly created instance. This will ensure that its IP address remains static and that the cart laptops will always have access to the server.

## Setting up Cognito

[AWS Cognito](https://aws.amazon.com/cognito/) is used for user authentication, ensuring that only JACart team members can access the remote dashboard as it will be served over a public IP.

Go to your Cognito dashboard and click "Create User Pool".
- Keep the application type as "Traditional web application". Name the applcation whatever you like - the existing server uses "Remote Dashboard"
- Currently, only email is used as a sign-in identifier. You may also select "Phone number" or "Username" if desired.
- Current sign-up attributes are email, first name, and last name. Requiring first/last name was chosen over username to make it easier to identify which team member an account belongs to, but username can be used instead.
- **Ensure that the EC2 instance's Elastic IP is used for the return URL** (i.e. `https://xx.xxx.xxx.xx`)

Once a user pool has been created, select it and navigate to "App clients"
- Select the application you created previously
- Scroll down to "Quick setup guide", and make sure "React" is selected
- Most of the setup process has been completed already. **Copy the `cognitoAuthConfig` object included in the example code - it will be needed later**.
	- It should look something like this:
	  ```ts
		const cognitoAuthConfig = {
		  authority: "https://cognito-idp.us-east-1.amazonaws.com/us-east-1_A8zO9jTLK",
		  client_id: "<string of letters/numbers>",
		  redirect_uri: "https://<server-ip-address>/",
		  response_type: "code",
		  scope: "email openid phone",
		};
	  ```

# Instance Setup

To set up your new EC2 instance, first SSH into the instance using the instructions provided by AWS.

The command should be something like:
`sudo ssh -i "location/to/admin.pem" ec2-user@<server-ip-address>`

## Required Packages

Install the following packages:
- ZeroTier CLI
	- `curl -s https://install.zerotier.com | sudo bash`
- Redis
	- `dnf install redis6`
- Git
	- `dnf install git`
- Python
	- `dnf install python3`
- Node.js
	- `dnf install nodejs`
- PM2
	- `npm insatll pm2 -g`

## Project Setup

Clone the Remote Dashboard repository to your instance:
`git clone https://github.com/JACart2/dashboard`

This will create a folder named `dashboard`, which contains folders for both the server and user interface portions of the remote dashboard.

Navigate to `dashboard/server` and run `npm i`. Do the same in `dashboard/ui`.

### Code Changes

Some changes need to be made to the code in order to account for the new EC2 instance. This can be done outside the SSH session if that's easier.

`/server/src/server.ts`
- Ensure that both IP addresses are updated:
- ```ts
  cors: {
    origin: "https://<server-ip-address>:8000",
    methods: ["GET", "POST", "PUT"],
  ```
	- _Keep the port at the end (`:8000`)_
- ```ts
  app.use(
  cors({
    origin: (origin, callback) => {
      const allowedOrigins = ["https://<server-ip-address>", "http://localhost:8000"];
  ```

`/ui/main.tsx`
- Update `cognitoAuthConfig` with the code you copied earlier
	- **Do not remove `onSigninCallback()`**
	- The code should look like this:
	  ```ts
		const cognitoAuthConfig = {
		  authority: "https://cognito-idp.us-east-1.amazonaws.com/us-east-1_A8zO9jTLK",
		  client_id: "<client ID>",
		  redirect_uri: "https://<server-ip-address>/",
		  response_type: "code",
		  scope: "email openid phone",
		  onSigninCallback: () => {
			window.history.replaceState({}, document.title, window.location.pathname);
		  }
		};
	  ```

- - -

Additionally, make a similar change in the JACart `ui` repository:

`/src/services/vehicleService.ts`
- ```ts
	const DEFAULT_SERVER_IP = "https://<server-ip-address>/";
  ```

## Test Progress So Far

Before continuing, make sure everything works up to this point.

Inside the SSH session:
- Navigate to `/dashboard/ui/`
- Run `npm run build`
- Navigate to `/dashboard/server/`
- Run `npm run dev`
- In your browser, navigate to `https://<server-ip-address>/`

You should be prompted for an AWS Cognito login. Create a new account for yourself.
Once authenticated, you should be redirected to the remote dashboard.

## PM2

PM2 is a process manager that we will use to run the server.

Reasons for doing so:
- Ensures that only one server instance exists at a time
- Makes it easy to run/restart/stop the server
- Allows control of the server between SSH sessions
- Can restart the server automatically if the instance ever resets

To configure PM2, do the following:
- Navigate to `/dashboard/server/`
- Run `pm2 start npm --name <process-name> -- run dev`
	-`<process-name>` is the name of the PM2 process. You can name it whatever you want, like "`remote-dashboard`". You will use this name if you ever want to start, stop, restart, or otherwise access the process.
	- Make sure you include the space between "`--`" and "`run dev`"

**PM2 Usage**
- `pm2 start <process-name>`
	- Start the server
- `pm2 stop <process-name>`
	- Stop the server
- `pm2 restart <process-name>`
	- Restart the server
- `pm2 logs <process-name>`
	- View the server process' output

- - -

To ensure that PM2 is configured correctly, make sure you run `pm2 start <process-name>` and access the remote dashboard in your browser using the same steps as before.

If everything works, you should be good to go. When a cart is taken out to test, check to see if it can connect to the server:
- Make sure the cart is connected to the internet
- Set up the cart like normal and wait for its UI to open in the browser
- Access the remote dashboard on a separate device
- You should see a cart named "James" listed in the remote dashboard
- Once the cart begins navigating, you should see its location update as it moves
