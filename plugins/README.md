# Creating Spraxium plugins

A Spraxium plugin is an npm package that brings a module and its configuration to a bot. Package a feature as a plugin when several bots need it and each bot should be able to activate it with a package name. Keep code that belongs to a single bot in that bot's feature modules.

This guide builds `@acme/ready-message`, a plugin that logs a configurable message when the bot is ready. The example uses Spraxium 0.12 and legacy TypeScript decorators.

## How registration works

1. The bot installs the package and adds its exact name to `plugins` in `spraxium.config.ts`.
2. Core imports the package's `spraxium-plugin` entry, merges its defaults with the bot's options, and validates the result against the schema. Invalid options or duplicate plugin IDs stop startup and appear in the Spraxium logger.
3. Core makes the validated options available under the plugin's configuration token and loads its module. Providers can inject the options and use the same lifecycle hooks, listeners, commands, and dependency injection as application providers.

The package also publishes a JSON manifest. The CLI uses it to discover the plugin for type generation and reads the option type from the package's TypeScript declaration.

## Define the options and schema

Create `src/ready-message.options.ts`. The `message` option is required. The plugin supplies the default for `enabled` in its descriptor.

~~~ts
import { type PluginSchema, PluginSchemaType } from '@spraxium/core';

export interface ReadyMessageOptions {
  message: string;
  enabled?: boolean;
}

export const READY_MESSAGE_OPTIONS = Symbol('acme.ready-message.options');

export const readyMessageSchema: PluginSchema = {
  type: PluginSchemaType.Object,

  properties: {
    message: {
      type: PluginSchemaType.String,
      description: 'Message written to the logger when the bot is ready.',
      minLength: 1,
    },

    enabled: {
      type: PluginSchemaType.Boolean,
      description: 'Whether the plugin writes its ready message.',
    },
  },

  required: ['message'],
  additionalProperties: false,
};
~~~

`properties` describes each option. `required` lists the keys that must be present after defaults are applied. `additionalProperties: false` reports spelling mistakes in option names. Use `items` for arrays, `enum` for a fixed list of values, and `minimum` or `maximum` for numeric bounds.

Use `PluginSchemaType` to declare types. It includes `Object`, `Array`, `String`, `Number`, `Integer`, `Boolean`, `Null`, and `Function`. Use JSON values for published defaults so tooling can read them. A callback supplied by the bot can be declared with `PluginSchemaType.Function` in the schema and passed in its TypeScript configuration.

## Use options in a provider

Create `src/ready-message.service.ts`. The provider injects the same symbol the plugin will declare in its descriptor. Its `onReady` hook runs when the Discord client is ready.

~~~ts
import { Inject, Injectable, type SpraxiumOnReady } from '@spraxium/common';
import { Logger } from '@spraxium/logger';

import { READY_MESSAGE_OPTIONS, type ReadyMessageOptions } from './ready-message.options.js';

@Injectable()
export class ReadyMessageService implements SpraxiumOnReady {
  private readonly logger = new Logger(ReadyMessageService.name);

  constructor(
    @Inject(READY_MESSAGE_OPTIONS)
    private readonly options: Readonly<ReadyMessageOptions>,
  ) {}

  onReady(): void {
    if (this.options.enabled) this.logger.info(this.options.message);
  }
}
~~~

Register the provider in `src/ready-message.module.ts`. This is the module Core will load for the consuming bot.

~~~ts
import { Module } from '@spraxium/common';

import { ReadyMessageService } from './ready-message.service.js';

@Module({
  providers: [ReadyMessageService],
})
export class ReadyMessageModule {}
~~~

## Declare the plugin's entry

Create `src/ready-message.plugin.ts`. The `id` must match the `name` in `package.json`. The `configToken` must be the same symbol the provider injects. Each plugin creates its own symbol.

~~~ts
import { definePlugin } from '@spraxium/core';

import { ReadyMessageModule } from './ready-message.module.js';
import {
  READY_MESSAGE_OPTIONS,
  type ReadyMessageOptions,
  readyMessageSchema,
} from './ready-message.options.js';

export default definePlugin<ReadyMessageOptions>({
  id: '@acme/ready-message',

  module: ReadyMessageModule,
  configToken: READY_MESSAGE_OPTIONS,

  schema: readyMessageSchema,
  defaults: {
    enabled: true,
  },
});
~~~

The generic type defines the options a bot can write in TypeScript. The schema checks the values at runtime, including values assembled from the environment. Keep the two in sync. Bot options override defaults. Nested data objects merge, arrays replace their defaults, and `undefined` leaves the default in place.

## Build the package and its manifest

Use a package name under a scope you control. Declare Spraxium packages as peer dependencies so the plugin uses the bot's framework instance. Add them as development dependencies so the plugin also builds in its own checkout. Add the exports and the build script to `package.json`.

~~~json
{
  "name": "@acme/ready-message",
  "version": "0.1.0",
  "description": "Logs a message when a Spraxium bot is ready.",
  "type": "module",
  "files": ["dist"],
  "exports": {
    "./spraxium-plugin": {
      "types": "./dist/ready-message.plugin.d.ts",
      "import": "./dist/ready-message.plugin.js"
    },
    "./spraxium.plugin.json": "./dist/spraxium.plugin.json"
  },
  "scripts": {
    "build": "tsc -p tsconfig.json && node scripts/write-plugin-manifest.mjs"
  },
  "peerDependencies": {
    "@spraxium/common": "^0.12.0",
    "@spraxium/core": "^0.12.0",
    "@spraxium/logger": "^0.12.0"
  },
  "devDependencies": {
    "@spraxium/common": "^0.12.0",
    "@spraxium/core": "^0.12.0",
    "@spraxium/logger": "^0.12.0",
    "typescript": "^7.0.2"
  }
}
~~~

Set `tsconfig.json` to emit JavaScript and declaration files into `dist`. The `.js` specifiers in the TypeScript examples work with Node's ESM resolution after the build.

~~~json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "rootDir": "src",
    "outDir": "dist",
    "declaration": true,
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "useDefineForClassFields": false,
    "strict": true,
    "skipLibCheck": true
  },
  "include": ["src/**/*.ts"]
}
~~~

Create `scripts/write-plugin-manifest.mjs`. `definePlugin` already builds the serializable metadata from the schema and defaults. Add npm metadata from `package.json` before writing the exported JSON file.

~~~js
import { readFile, writeFile } from 'node:fs/promises';

import plugin from '../dist/ready-message.plugin.js';

const packageFile = new URL('../package.json', import.meta.url);
const pkg = JSON.parse(await readFile(packageFile, 'utf8'));

if (plugin.id !== pkg.name) {
  throw new Error('The plugin ID must match the package name.');
}

const manifest = {
  ...plugin.manifest,
  version: pkg.version,
  description: pkg.description,
  compatibility: pkg.peerDependencies['@spraxium/core'],
};

await writeFile(
  new URL('../dist/spraxium.plugin.json', import.meta.url),
  JSON.stringify(manifest, null, 2) + '\n',
);
~~~

Build and pack locally. The archive should contain the JavaScript entry, its declarations, and `spraxium.plugin.json`.

~~~sh
npm install
npm run build
npm pack
~~~

## Install and activate it in a bot

Install the package with your package manager. During development, you can install the tarball from the previous step in the bot instead.

~~~sh
pnpm add @acme/ready-message
pnpm exec spraxium plugin sync
~~~

Add the package to the bot's `spraxium.config.ts`. The provider starts with `enabled: true` from the descriptor, so the bot only needs to set the message.

~~~ts
import { defineConfig } from '@spraxium/core';

export default defineConfig({
  plugins: {
    '@acme/ready-message': {
      message: 'The support bot is ready.',
    },
  },
});
~~~

`spraxium plugin sync` writes `src/spraxium-plugins.generated.d.ts`. It adds the package's exported option type to the bot's configuration types. Both `spraxium dev` and `spraxium build` sync on startup. If the bot checks its config in a separate TypeScript project, include the generated declaration in that project.

Run the bot and look for the configured line in the Spraxium logger. Try an empty `message` to see the schema reject it at startup. If Core reports a duplicate ID or a missing entry, check that the configured name, the package name, and the descriptor ID match. When editor types are missing, confirm that both exported files exist in the installed package and rerun the sync.

[Plugin registration and migration](https://spraxium.com/en/guide/config-plugins) · [Schema field reference](https://spraxium.com/en/guide/config-creating-plugins)
