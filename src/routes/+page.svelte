<script lang="ts">
    import TerminalWindow from "$lib/terminal/terminal-window.svelte";
    let count = $state(0)
	function incrementCounter() {
        count ++
	}
</script>


<maincontainer class="justify-center">
    <TerminalWindow/>
</maincontainer>

<style>

    mainContainer {
        background-color: white;
        height: 100vh;
        display: flex;
        align-items: center;
        justify-content: center;
    }
</style>