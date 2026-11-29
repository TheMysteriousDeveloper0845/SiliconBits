<svelte:head>
  <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-4860967711062471" crossorigin="anonymous"></script>
</svelte:head>

<script lang="ts">
	let { children } = $props();

  async function submitForm(e: SubmitEvent) {
    e.preventDefault();
    document.querySelectorAll("#buttonContainer button").forEach(b => b.setAttribute("disabled","true"));
    const form = e.currentTarget as HTMLFormElement;
    const data = Object.fromEntries(new FormData(form));
    const res = await fetch(
      "https://script.google.com/macros/s/AKfycbzJSrys4DG-WThZjXRhj4V4rRpRhuUs9GHfVmU6bkamLFlv2EWQhEn1xVUcl0q19ps8/exec", {
        method: "POST",
        headers: { "Content-Type": "text/plain;charset=utf-8" },
        body: JSON.stringify(data),
      }
    );
    if (res.ok) {
      alert("Form submitted successfully!");
      document.querySelector("dialog")?.close();
    }
    else alert("Form error!");
    document.querySelectorAll("#buttonContainer button").forEach(b => b.removeAttribute("disabled"));
  }
</script>

<header><a href="/"><h1>Silicon Bits</h1></a></header>
<main>{@render children()}</main>
<dialog>
  <h3>Contact Form</h3>
  <form onsubmit={submitForm} method="POST">
    <input type="text" placeholder=" Name ..." id="formName" name="name" required/>
    <input type="email" placeholder=" Email ..." id="formName" name="email" required/>
    <textarea placeholder=" Message ..." id="formText" name="text" required></textarea>
    <div id="buttonContainer">
      <button type="button" onclick={()=>document.querySelector("dialog")?.close()}>Close</button>
      <button type="submit">Submit</button>
    </div>
  </form>
</dialog>
<footer>
  <div style="text-align: left;" id="technoUsed">
    <b><u>Technologies Used:</u></b>
    &nbsp;&nbsp;<a href="https://svelte.dev/" target="_blank"><img height="15" width="15" src="https://cdn.jsdelivr.net/npm/simple-icons@v14/icons/svelte.svg" alt=""/>&nbsp;Svelte</a>
    &nbsp;&nbsp;<a href="https://www.c-language.org/" target="_blank"><img height="15" width="15" src="https://cdn.jsdelivr.net/npm/simple-icons@v14/icons/c.svg" alt=""/>&nbsp;C programming language</a>
    &nbsp;&nbsp;<a href='https://www.raylib.com/' target="_blank"><img height="15" width="15" src="https://cdn.jsdelivr.net/npm/simple-icons@v14/icons/raylib.svg" alt=""/>&nbsp;Raylib library</a>
    &nbsp;&nbsp;<a href="https://webassembly.org/" target="_blank"><img height="15" width="15" src="https://cdn.jsdelivr.net/npm/simple-icons@v14/icons/webassembly.svg" alt=""/>&nbsp;WebAssembly</a>
  </div>
  <div style="display: flex; justify-content: space-evenly;" id="contactAndDonate">
    <div><button onclick={()=>document.querySelector("dialog")?.showModal()}><img src="/envelope.png" alt=""/>Contact</button></div>
    <div><a href="https://ko-fi.com/themysteriousdeveloper" target="_blank"><img src="/kofi.png" alt=""/>Donate</a></div>
  </div>
</footer>

<style>
  :root{
    --header-height: 100px;
    --text-color: #eee;
    --main-font: "Patrick Hand"
  }

  header{
    height: var(--header-height);
    border-bottom: solid 3px black;
    display: flex;
    align-items: center;
    justify-content: center;
    box-sizing: border-box;
    
    a{
      text-decoration: none;
      color: var(--text-color);
      font-family: var(--main-font);

      h1{
        margin: 0;
        font-weight: normal;
        font-size: 40px;
        text-align: center;
        border-bottom: solid 1px var(--text-color);
      }

      &:visited{
        text-decoration: none;
        color: var(--text-color);
      }
    }
  }

  main{
    font-family: var(--main-font);
    min-height: calc(100vh - var(--header-height));
  }

  dialog {
    font-family: var(--main-font);
    outline: none;
    background-color: #444;
    border-radius: 10px;
    padding: 20;

    h3 {
      font-size: 40px;
      line-height: 46px;
      margin: 0;
      text-align: center;
    }

    input, textarea{
      width: 400px;
      margin-top: 10px;
      display: block;
      resize: none;
      caret-color: black;
      border: black 2px solid;
      font-size: 20px;
      line-height: 24px;
      border-radius: 6px;
      font-family: var(--main-font);
      outline: none;
      background-color: #666;
      text-overflow: ellipsis;

      &::placeholder{
        color: #444;
      }
    }

    input {
      padding: 2px 3px;
    }

    textarea {
      padding: 4px 3px;
      height: 100px;
    }

    #buttonContainer{
      margin-top: 10px;
      display: flex;
      justify-content: space-evenly;

      button {
        font-size: 20px;
        line-height: 24px;
        border-radius: 6px;
        font-family: var(--main-font);
        background-color: #444;
        border: black 3px solid;
        transition: 0.5s linear background-color;
        
        &:not(:disabled):hover {
          cursor: pointer;
          background-color: #aaa;
        }
      }
    }
  }

  footer{
    font-family: var(--main-font);
    border-top: solid 3px black;
    box-sizing: border-box;
    display: grid;
    grid-template-columns: 50% 50%;
    padding: 20px 10px 30px;
    align-items: start;
    margin-top: 20px;
      
    #contactAndDonate div {
      border-radius: 10px;
      border: black 3px solid;

      a, button{
        font-family: var(--main-font);
        cursor: pointer;
        color: black;
        transition: 0.5s linear background-color;
        line-height: 30px;
        font-size: 20px;
        height: 30px;
        box-sizing: border-box;
        display: block;
        border-radius: 5px;
        text-decoration: none;
        padding: 0px 4px 0px 14px;
        position: relative;
        border: none;
        background-color: #444;

        img{
          border-radius: 8px;
          background-color: #444;
          height: 24px;
          rotate: -45deg;
          position: absolute;
          left: -10px;
          top: -10px;
        }

        &:hover{
          background-color: #aaa;
        }
      }
    }

    #technoUsed {
      font-size: 20px;
      a{
        color: black;
        text-decoration: none;
        display: inline-block;

        &:hover{
          border-bottom: 2px solid #000; 
        }
      }
    }
  }
</style>