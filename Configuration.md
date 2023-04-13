The project environment variables can be modified by modifying the `.next.config.js` file stored at `/`. 

The following is an example:

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
	reactStrictMode: true,
	env: {
		// Displays additional information on the interface for debugging purposes
		DEV_MODE: false,
	},
};

module.exports = nextConfig;

```