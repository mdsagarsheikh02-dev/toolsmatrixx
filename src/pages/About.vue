<script setup lang="ts">
import { useHead } from '@vueuse/head';

useHead({ title: 'Legal & About - ToolsMatrixx' });

const legalContent = `
# ToolsMatrixx

ToolsMatrixx is a premium-branded collection of online tools for developers, creators, and IT professionals.

## Open-source software and attribution

This website is a modified and rebranded version of **IT Tools**, originally created by [Corentin Thomasset](https://corentin.tech/) and contributors. The upstream project is available at [github.com/CorentinTh/it-tools](https://github.com/CorentinTh/it-tools).

IT Tools and this modified distribution are licensed under the **GNU General Public License, version 3 (GPL-3.0)**. The original copyright notices and license terms are retained. Changes in this distribution include branding, page metadata, support links, and deployment configuration.

## Corresponding source code

The complete corresponding source code for this modified version, including build instructions and license notices, is available here:

[Download ToolsMatrixx source code](/source-code.zip)

[Read the GPL-3.0 license](/LICENSE.txt)

## Premium access and support

ToolsMatrixx may charge for access, hosting, maintenance, or support. Any such charge does not change the software license or the freedoms granted by GPL-3.0.

For support and contact, visit the [ToolsMatrixx contact page](https://toolsmatrixx.blogspot.com/p/contuct.html).
`;
</script>

<template>
  <c-markdown :markdown="legalContent" mx-auto mt-50px max-w-700px />
</template>
