<template>
  <div ref="comments"></div>
</template>

<script>
export default {
  mounted() {
    const script = document.createElement("script");
    script.src = "https://utteranc.es/client.js";
    script.async = true;
    script.setAttribute("repo", "JesusAlejandroGM/comentarios-arquitectura-utterances");
    script.setAttribute("issue-term", "pathname");
    script.setAttribute("label", "comments");
    script.setAttribute("theme", "github-light");
    script.setAttribute("crossorigin", "anonymous");

    this.$refs.comments.appendChild(script);
  }
};
</script>
