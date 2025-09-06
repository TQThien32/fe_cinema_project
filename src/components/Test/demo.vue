<template>
    <table class="table table-hover table-bordered">
        <thead>
            <tr>
                <th>RefNo</th>
                <th>CreditAmount</th>
                <th>Description</th>
                <th>Transaction Date</th>
            </tr>
        </thead>
        <tbody>
            <template v-for="(value,index) in list_giao_dich" :key="index">
                <tr>
                    <td>{{ value.refNo }}</td>
                    <td>{{ value.creditAmount }}</td>
                    <td>{{ value.description }}</td>
                    <td>{{ value.transactionDate }}</td>
                </tr>
            </template>
        </tbody>
    </table>
</template>
<script>
import axios from 'axios';

export default {
    data() {
        return {
            list_giao_dich:[],
        }
    },
    mounted() { 
        this.loadGiaoDich()
    },
    methods: {
        loadGiaoDich(){
            const payload = {
                "USERNAME"  : "THANHTRUONG2311",
                "PASSWORD"  : "TruongCuaMaiLinh2809",
                "DAY_BEGIN" : "09/07/2025",
                "DAY_END"   : "10/07/2025",
                "NUMBER_MB" : "1910061030119"
            };
            axios
                .post("https://api-mb.dzmid.io.vn/api/transactions",payload)
                .then((res)=>{
                    this.list_giao_dich = res.data.data.transactionHistoryList
                })
        }
    },
}
</script>
<style>
    
</style>