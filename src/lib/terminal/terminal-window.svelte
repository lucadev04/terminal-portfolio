<script>
    import TerminalCli from "./terminal-cli.svelte";
    let open = $state(false)
</script>

<terminal-window>
    <top-bar>
        <p class="justify-center">Terminal</p>
        <button-min><span></span></button-min>
        <button-max><span></span></button-max>
        <button-close><span></span></button-close>
    </top-bar>
    <TerminalCli />
</terminal-window>

<style>
    terminal-window {
        background-color: black;
        width: 1000px;
        height: 500px;
        border-radius: 10px;

        display: flex;
        flex-direction: column;
    }

    top-bar {
        background-color: #272a34;
        width: 100%;
        height: 40px;
        border-radius: 10px 10px 0 0;

        display: flex;
        flex-direction: row;
        justify-content: flex-end;
        align-items: center;
        gap: 8px;
        padding-right: 10px;
    }

    top-bar p {
        position: absolute;
        left: 50%;
        transform: translateX(-50%);
        color: white;
        margin: 0;
        pointer-events: none;
    }

    button-min {
        background-color: #fd7d00;
        color: black;
        width: 15px;
        height: 15px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
    }
    button-min:hover span {
        display: none
    }   

    button-min:hover:before {
        content: "-"
    }

    button-max {
        background-color: #377cf1;
        color: black;
        width: 15px;
        height: 15px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
    }
    button-max:hover span {
        display: none
    }   

    button-max:hover:before {
        content: "+"
    }

    button-close {
        background-color: #d31919;
        color: black;
        width: 15px;
        height: 15px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
    }
    button-close:hover span {
        display: none
    }   

    button-close:hover:before {
        content: "x"
    }

</style>