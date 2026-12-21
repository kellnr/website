<script setup lang="ts">
import BlogPostTemplate from "@/components/blog/BlogPostTemplate.vue";
import TextBlock from "@/components/elements/TextBlock.vue";
import SubHeader from "@/components/elements/SubHeader.vue";
</script>

<template>
  <BlogPostTemplate title="Update to 7.7.0 required">
    <TextBlock>First of all: I wish you all a Merry Christmas and a Happy New Year! I hope you find some time off screen
      to enjoy with your loved ones. Unfortunately, I have a task for you when you are back in the office next year.
      Kellnr has become quite popular over the last years, which is nice. However, versions before 7.7.0 called
      <i>crates.io</i> APIs that were meant for occasional lookups, not for millions of requests by another open source
      project.
    </TextBlock>

    <SubHeader id="the-issue">The Issue</SubHeader>
    <TextBlock>
      On 2027-02-01, <i>crates.io</i>
      <a href="https://blog.rust-lang.org/2026/12/18/crates-io-api-crate-versions/">changes</a>
      <code>GET /api/v1/crates/{name}</code>. The response will no longer contain <code>versions</code>,
      <code>keywords</code> and <code>categories</code> unless they are requested explicitly, and
      <code>?include=versions</code> will be rejected with <code>400 Bad Request</code>.
    </TextBlock>
    <TextBlock>
      Kellnr's crates.io proxy requested this endpoint on every index change, with all versions and their metadata,
      although it needs only the description and the licenses. The <i>crates.io</i> team
      <a href="https://github.com/kellnr/kellnr/issues/1570">reported</a> that about 2.2 million such requests per week
      come from Kellnr installations. Releases before 7.5.0 expect the <code>versions</code> field. After 2027-02-01,
      their sync fails to fetch descriptions and licenses, and the crates.io license filter no longer has license data.
    </TextBlock>
    <TextBlock>
      Kellnr 7.5.0 <a href="https://github.com/kellnr/kellnr/pull/1541">fixed the proxy</a>: it requests the crate with
      <code>?include=</code> (about 1 kB instead of the full version list) and fetches licenses only when the license
      filter needs them, and only for versions without a stored license. Kellnr 7.7.0
      <a href="https://github.com/kellnr/kellnr/pull/1571">does the same</a> for the crate description shown in the web
      UI, the last place that still requested the full response.
    </TextBlock>

    <SubHeader id="please-update">Please Update Kellnr</SubHeader>
    <TextBlock>
      Please update your installation to Kellnr 7.7.0 or later before 2027-02-01. The update works like any other
      update: install the new version over the current one. The
      <RouterLink to="/documentation#installation">installation documentation</RouterLink> describes the steps for
      Docker, Helm, binaries and package managers. If you still run Kellnr 6, read
      <RouterLink to="/blog/kellnr-v7">what changes with Kellnr 7</RouterLink> first.
    </TextBlock>
    <TextBlock>
      If you know other teams that run Kellnr, please share this post with them. Every updated installation reduces the
      load on <i>crates.io</i>, which the Rust community runs for all of us. Thank you!
    </TextBlock>
  </BlogPostTemplate>
</template>
