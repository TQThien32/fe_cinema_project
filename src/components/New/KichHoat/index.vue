<template>
    aaaaaaaaaa
</template>
<script>
import axios from 'axios'
export default {
    data() {
        return {
            hash_reset : this.$route.params.hash_reset,
        }
    },
    mounted() {
        this.kichHoat()
    },
    methods: {
        kichHoat(){
            var payload={
                hash_reset: this.hash_reset
            };
            axios
                .post("https://be-suncinema.deloydz.com/api/kich-hoat", payload)
                .then((res) => {
                    if (res.data.status) {
                        this.$toast.success(res.data.message);
                        this.$router.push('/new-dang-nhap')
                    } else {
                        this.$toast.error(res.data.message);
                    }
                });
        }
    },
}
</script>
<style>
    
</style>