<template>
    <table class="table table-border">
        <tr>
            <th>id</th>
            <th>name</th>
            <th>tuoi</th>
        </tr>
        <tr v-for="(value, index) in list_student" :key="index">
            <td>{{ index+2 }}</td>
            <td>{{ value.name }}</td>
            <td>{{ value.age }}</td>
        </tr>

    </table>
</template>
<script>
import axios from 'axios';

const api = axios.create({
    baseURL: 'http://localhost:8080/student'
});
export default {
    data() {
        return {
            student: {},
            list_student: []
        }
    },
    mounted() {
        this.get()
    },
    methods: {
        // add(){
        //     axios
        //         .post('http://localhost:8080/student/postSTD',this.student)
        //         .then((res)=>{
        //             if(res)
        //         })
        // }
        get() {
            axios.get('http://localhost:8080/student/getSTD')
                .then((res) => {
                    this.list_student = res.data;
                    console.log(res.data)
                });
        },
    },
}
</script>
<style></style>