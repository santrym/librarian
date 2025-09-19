<template>
    <div class="flex-container">
        <div>
            <!-- Game content goes here --> 
             Game content
             <div id="librarian">
                <img src="../assets/images/LibrarianAngerChart.png" alt="Librarian" width="200" height="200">
             </div>
        </div>
    </div>
</template>

<script>
export default {
    data() {
        return {
            // Component data goes here
            angerLevel: 0,
            isGameActive: true,

        };
    },
    watched: {
        // Watchers go here
        angerLevel(newValue) {
            if (newValue > 10) {
                console.log("Anger Level above 10.");
            } else if(newValue > 20) {
                console.log("Anger Level above 20.");
            }
        }
    },
    mounted() {
        console.log("LibrarianGameWindow component mounted.");
    }
}
</script>

<style lang="scss" scoped>

.flex-container {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 80vh; /* Adjust height as needed */
    background-color: #f0f0f0; /* Optional: Add a background color */
    padding-top: 20px;
}

</style>