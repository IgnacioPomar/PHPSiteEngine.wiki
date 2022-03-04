# How to use the WebEngine
Just place the WebEngine in the root.

Then, you must create a Plugin folder and a skin folder inside both directories.


# Skins
In the skins folder you must add your custom skin folder (you can add some, and latter, choose which one you want)

Is expected to have a loginForm.htm file inside your skin. The rest is up to you.

So, you should see something like:
/webroot/skins/_myOwnSkin_/tmplt/loginForm.htm

It can be something like:
`
<!DOCTYPE html>
<html>
<head>

<title>W2W login</title>
<link rel="icon" href="@@skinPath@@img/favicon.svg" />

<link rel="stylesheet" href="@@skinPath@@css/login.css" />

</head>
<body>
	<div class="loginbox">
		<div class="logo">
			<img src="@@skinPath@@img/logo.svg" alt="Logo" />
		</div>
		<div class="form">
			<form method="post">
				<div>
					<img src="@@skinPath@@img/user.svg" class="inputIcon"/>
					<input type='email' id='user' name='user' required='required' value='' placeholder='Email' autocomplete="username"/>
				</div>
				<div>
					<img src="@@skinPath@@img/padlock.svg" class="inputIcon"/>
					<input type='password' id='password' name='password' required='required' value='' placeholder='Password' autocomplete="current-password"/>
				</div>
				<input type='submit' value='Login' />
			</form>
		</div>
	</div>
</body>
</html>
`


You can also have a flavor skin:
/webroot/skins/_myOwnSkin.winter_/tmplt/loginForm.htm


In the plgs folder you must add your custom plugins folder (you can add some, and latter, choose which one you want)

