<template>
  <div>
    <h1>Show Book</h1>
    <p>Book ID: {{ book.id }}</p>
    <p>Title: {{ book.title }}</p>
    <p>Author: {{ book.author }}</p>
    <p>Genre: {{ book.genre }}</p>
    <p>Price: {{ book.price }}</p>
    <p>Publication Date: {{ book.publicationDate }}</p>
  </div>
</template>

<script>
import BooksService from '../../services/BooksService'

export default {
  data () {
    return {
      book: {}
    }
  },
  async created () {
    const bookId = this.$route.params.bookId
    this.book = (await BooksService.show(bookId)).data
  }
}
</script>

<style scoped>
</style>