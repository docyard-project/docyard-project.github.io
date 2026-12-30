<script lang="ts">
// Proves to Google Search Console who owns the site. It adds a tag to the
// page's head and shows nothing. Google checks the tag again from time to
// time, so it has to stay on the home page.
export default defineComponent({
  setup() {
    useHead({
      meta: [
        {
          name: "google-site-verification",
          content: "X8dwSN1sY9qMoHHs4PscH5Et5CA9AMl7cE5938m9jjM",
        },
      ],
    });
    return () => null;
  },
});
</script>
