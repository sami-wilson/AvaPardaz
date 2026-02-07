<template >
    
        <!-- <h1>How To Add Two Way Binding Im Muiltiple Input Boxes</h1> -->
        <label for="">football</label>
        &nbsp;
        <input type="checkbox" value="football" v-model="sports">
        <br>
           <label for="">cricket</label>
        &nbsp;

        <input type="checkbox" value="cricket" v-model="sports">
        <br>
           <label for="">swimming</label>
        &nbsp;
        <input type="checkbox" value="swimming" v-model="sports">
        <br>

        <label for="">player name ::</label>
        &nbsp;
        &nbsp; 
        <label for="">smith</label>
        &nbsp;
        <input type="radio" value="name" id="name">
        &nbsp;
          <label for="">john</label>
        &nbsp;
        <input type="radio" value="name" id="name">
        <br>
        <h3 >selected sports: {{sports}}</h3>
        <button ></button>
        <button ></button>
    
</template>
<script>
export default {
    data() {
        return {
            sports : [],
        }
    },
    
}
</script>
<style lang="css" scoped>

    
</style>