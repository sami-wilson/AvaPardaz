<template>
    <h1>Simple Form</h1>
    <label for="">Username</label> &nbsp;
    <input type="text" name="" id="" placeholder="username" v-model="form.username">
     <br>
    <label for="">PassWord</label> &nbsp;
    <input type="password" name="" id="" placeholder="PassWord" v-model="form.passwor" >
    <br>
    <button v-on:click="login">Sign Up</button>
    <input type="text" >


</template>

<script>
export default {
    name: "form",
    data() {
        return {
            form:{
                username : "",
                passwor :"",
            }
        }
    },
    methods: {
        login (){
            console.log("login data", this.form)
        }
    },

}

</script>

<style></style>