## Server packages vs. client packages vs. mixed packages

- How?
- All installed by administrators
  - A bit odd to have to contact your administrator to have emojis in your client...
- Users must have an option to disable packages installed by administrators

## Installation of packages

Should be as simple as installing the package.

For a global installation of shout, this should be:

```sh
npm install -g shout-package-emoji
```

*Actually, globally-installed packages cannot be required without some sort of rain dance (several dances available according to Google/StackOverflow)*

For a local installation of shout (download the repository and run from there) this could be

```sh
npm install shout-package-emoji
```

## Configuration of packages

~~This should be as simple as adding a package npm name into an array in the config setting. For example:~~

```js
packages: ["shout-package-emoji"]
```

This should be automatically picked up based on the list of installed packages.

- How do newly installed packages get picked up by the server or client?

## Technology

I suggest that we have packages being modules and we use browserify to require into shout.js. I had initially thought about using ES6 modules and rollup, but you can't do this with ES6 modules:

```js
var packages = [];
var modules = ["shout-module-emoji", "shout-module-channel-linker"];
for (let i = 0; i < modules.length; i++) {
	import test from modules[i];
	packages.add(test);
}
```

ES6 modules need to be statically analysed, so you need to give it a string literal, frustratingly.

We can take the list of packages from the config, and require them all, add them into a list, and we can call the particular functions on them when necessary.

```js
var packages = [];
var modules = []; // received from the config
for (var i = 0; i < modules.length; i++) {
	packages.add(require(modules[i]));
}

// Something later on

message = msg.message;
for (var i = 0; i < packages.length; i++) {
  message = packages[i].onReceiveMessage;
}
```

## Developing a package

Use [`npm link`](https://docs.npmjs.com/cli/link) to make a package available without having to publish a new release.

## Interface

First interface shall be small, with just 1 feature. We can add more in the future.

```js
exports =  {
	/**
	 * Run when shout receives a message from the server, and before the message
	 * is shown in the chat.
	 *
	 * This function is useful for changing what the message contains
	 *
	 * @param {string} message - The message received.
	 * @returns {string} the message to be shown on the client
	 */
	onReceiveMessage: function(message) {
		return message;
	}
};
```

Packages consuming the same event will not be invoked in a guaranteed order.