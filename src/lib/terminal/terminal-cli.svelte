<script lang="ts">
    import { onMount } from 'svelte';

    let terminalInput: HTMLInputElement | undefined;
    let terminalCli: HTMLElement | undefined;

    onMount(() => {
        // Event-Handler definieren
        const handleKeyDown = (e: KeyboardEvent) => {
            if (e.key === 'Enter' && terminalInput) {
                if (terminalInput.value == "clear") {
                    if (terminalCli) {
                        terminalCli.innerHTML = "";
                    }

                }
            }
        };

        document.addEventListener('keydown', handleKeyDown);
        return () => {
            document.removeEventListener('keydown', handleKeyDown);
        };
    });
</script>

<terminal-cli bind:this={terminalCli}>
        <pre>
                   __
                  // \
                  \\_/ //
''-.._.-''-.._.. -(||)(')
                   '''  
        </pre>
            <div>                                                                 
                
                Hello. Please type <span class="red">help</span> to see the full list of commands. <br/>Pressing TAB will complete commands. Press UP and DOWN buttons to access previous commands.</div>
                <br>
                <div class="comments"></div>
                <div class="comment-div">
                    <span class="text-green-300">luca</span>@user:~<span class="directory red"></span>$
                    <input id="terminal-input" bind:this={terminalInput}>
            </div>
        </terminal-cli>

<style>
    terminal-cli {
        padding: 5px;
    }
    input {
        border: none;
        outline: none;
        background: transparent;
        color: inherit;
        font: inherit;
        padding-left: 3px;
    }
</style>