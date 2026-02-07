<template lang="">
    <div class= 'main'>
        
        
        <h1>Email {{email}}</h1>
        <h1>MyName is :{{getname("sami ")}}</h1>
        <h1>MyPhone number {{phonenumber}}</h1>
        
        <button v-on:click="fun()">click</button>
        <button ></button>
       

     
    </div>
</template>
<script>
export default {
    data() {
        return {
            email :"samsanati@gmail.com",
            name :"samii" ,
            phonenumber :"09136208584"
        }
    },

    methods: {
        fun() {
            alert("sami");
        },
    
    getname (name){
     return name;
    }
    }
    
}
</script>
<style lang="css" scoped>
.main{
    color: red  ;
    text-align: center;

    



}

    
</style>