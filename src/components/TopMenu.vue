<template>
    <nav class="top-menu">
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#high-scores">High Scores</a></li>
        </ul>
    </nav>
</template>

<script>
export default {
    name: "TopMenu",
};
</script>

<style scoped>
.top-menu {
    background-color: #333;
    padding: 10px;
}

.top-menu ul {
    list-style: none;
    margin: 0;
    padding: 0;
    display: flex;
    gap: 15px;
}

.top-menu li {
    display: inline;
}

.top-menu a {
    color: white;
    text-decoration: none;
    font-weight: bold;
}

.top-menu a:hover {
    text-decoration: underline;
}
</style>