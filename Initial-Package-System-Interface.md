## Installation of packages

Should be as simple as installing the package.

For a global installation of shout, this should be:

    npm install -g shout-module-emoji

For a local installation of shout (download the repository and run from there) this could be

    npm install shout-module-emoji

## Configuration of packages

This should be as simple as adding a package npm name into an array in the config setting. For example:

    packages: ["shout-module-emoji"];

## Technology

I suggest that we have packages being modules and we use browserify to require into shout.js. I had initially thought about using ES6 modules and rollup, but you can't do this with ES6 modules:

```
var packages = [];
var modules = ["shout-module-emoji", "shout-module-channel-linker"];
for (let i = 0; i < modules.length; i++) {
	import test from modules[i];
	packages.add(test);
}
```

ES6 modules need to be statically analysed, so you need to give it a string literal, frustratingly.

We can take the list of packages from the config, and require them all, add them into a list, and we can call the particular functions on them when necessary.

```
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

## Interface

First interface shall be small, with just 1 feature. We can add more in the future.

```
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