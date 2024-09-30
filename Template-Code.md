프런트엔드 프로그램의 Vue 파일에 들어가는 템플릿 코드는 여기에 있는 내용을 복사해서 쓰시면 됩니다.

src/App.vue
```
<div class="min-h-screen bg-gray-100">
  <nav class="bg-white shadow-lg">
    <div class="max-w-7xl mx-auto px-4">
      <div class="flex justify-between">
        <div class="flex space-x-7">
          <div>
            <a href="#" class="flex items-center py-4 px-2">
              <span class="font-semibold text-gray-500 text-lg">도서 관리 시스템</span>
            </a>
          </div>
        </div>
        <div class="hidden md:flex items-center space-x-3">
          <RouterLink to="/" class="py-2 px-2 font-medium text-gray-500 rounded hover:bg-green-500 hover:text-white transition duration-300">도서 목록</RouterLink>
          <RouterLink to="/add" class="py-2 px-2 font-medium text-white bg-green-500 rounded hover:bg-green-400 transition duration-300">새 도서 추가</RouterLink>
        </div>
      </div>
    </div>
  </nav>

  <div class="max-w-7xl mx-auto py-6 sm:px-6 lg:px-8">
    <RouterView></RouterView>
  </div>
</div>
```

BookList.vue
```
<div class="bg-white shadow overflow-hidden sm:rounded-lg">
  <div class="px-4 py-5 sm:px-6">
    <h1 class="text-3xl font-bold leading-tight text-gray-900">도서 목록</h1>
  </div>
  <ul class="divide-y divide-gray-200">
    <li v-for="book in bookStore.books" :key="book.uuid" class="px-4 py-4 sm:px-6">
      <div class="flex items-center justify-between">
        <div class="flex items-center">
          <div class="ml-4">
            <div class="text-lg font-semibold text-gray-900">
              <RouterLink :to="{ name: 'book-detail', params: { id: book.id } }">
                  {{ book.title }}
              </RouterLink>
            </div>
            <div class="text-sm text-gray-500">
              {{ book.author }}
            </div>
          </div>
        </div>
      </div>
    </li>
  </ul>
</div>
```

AddBook.vue
```
<div class="bg-white shadow overflow-hidden sm:rounded-lg">
  <div class="px-4 py-5 sm:px-6">
    <h1 class="text-3xl font-bold leading-tight text-gray-900">새 도서 추가</h1>
  </div>
  <div class="px-4 py-5 sm:p-6">
    <form @submit.prevent="addBook" class="space-y-4">
      <div class="flex flex-col space-y-4">
        <div class="flex items-center">
          <label for="title" class="block text-sm font-medium text-gray-700 w-1/4">제목</label>
          <input type="text" id="title" v-model="book.title" required
                  class="mt-1 block w-3/4 border border-gray-300 rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm">
        </div>
        <div class="flex items-center">
          <label for="author" class="block text-sm font-medium text-gray-700 w-1/4">저자</label>
          <input type="text" id="author" v-model="book.author" required
                  class="mt-1 block w-3/4 border border-gray-300 rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm">
        </div>
        <div class="flex items-center">
          <label for="translator" class="block text-sm font-medium text-gray-700 w-1/4">번역자</label>
          <input type="text" id="translator" v-model="book.translator"
                  class="mt-1 block w-3/4 border border-gray-300 rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm">
        </div>
        <div class="flex items-center">
          <label for="publisher" class="block text-sm font-medium text-gray-700 w-1/4">출판사</label>
          <input type="text" id="publisher" v-model="book.publisher"
                  class="mt-1 block w-3/4 border border-gray-300 rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm">
        </div>
        <div class="flex items-center">
          <label for="purchase_date" class="block text-sm font-medium text-gray-700 w-1/4">구입일</label>
          <input type="date" id="purchase_date" v-model="book.purchasedate"
                  class="mt-1 block w-3/4 border border-gray-300 rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm">
        </div>
        <div class="flex items-center">
          <label for="purchase_location" class="block text-sm font-medium text-gray-700 w-1/4">구입처</label>
          <input type="text" id="purchase_location" v-model="book.purchaselocation"
                  class="mt-1 block w-3/4 border border-gray-300 rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm">
        </div>
        <div class="flex items-center">
          <label for="isbn" class="block text-sm font-medium text-gray-700 w-1/4">ISBN</label>
          <input type="text" id="isbn" v-model="book.isbn"
                  class="mt-1 block w-3/4 border border-gray-300 rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm">
        </div>
      </div>
      <div class="space-y-4">
        <div class="flex items-start">
          <label class="text-sm font-medium text-gray-700 mb-1 w-1/4">도서 커버</label>
          <div class="w-3/4">
            <div class="flex items-center justify-between mb-2">
              <span class="text-sm text-gray-500 truncate mr-2 flex-1">{{ selectedFileName || '선택된 파일 없음' }}</span>
              <button type="button" @click="openFileDialog" 
                      class="px-4 py-2 bg-blue-500 text-white rounded-md hover:bg-blue-600 transition duration-300 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
                파일 선택
              </button>
            </div>
            <div v-if="imagePreview" class="mt-2 border-2 border-gray-300 rounded-lg p-2">
              <img :src="imagePreview" alt="Book cover preview" class="max-w-full h-auto rounded-lg shadow-md">
            </div>
          </div>
        </div>
      </div>
      <div class="mt-6">
        <button type="submit"
                class="w-full flex justify-center py-2 px-4 border border-transparent rounded-md shadow-sm text-sm font-medium text-white bg-indigo-600 hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500">
          도서 추가
        </button>
      </div>
    </form>
  </div>
</div>
```

EditBook.vue
```
<div class="bg-white shadow overflow-hidden sm:rounded-lg">
  <div class="px-4 py-5 sm:px-6">
    <h1 class="text-3xl font-bold leading-tight text-gray-900">도서 수정</h1>
  </div>
  <div class="px-4 py-5 sm:p-6">
    <form @submit.prevent="updateBook" class="space-y-4">
      <div class="flex flex-col space-y-4">
        <div class="flex items-center">
          <label for="title" class="block text-sm font-medium text-gray-700 w-1/4">제목</label>
          <input type="text" id="title" v-model="book.title" required
                  class="mt-1 block w-3/4 border border-gray-300 rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm">
        </div>
        <div class="flex items-center">
          <label for="author" class="block text-sm font-medium text-gray-700 w-1/4">저자</label>
          <input type="text" id="author" v-model="book.author" required
                  class="mt-1 block w-3/4 border border-gray-300 rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm">
        </div>
        <div class="flex items-center">
          <label for="translator" class="block text-sm font-medium text-gray-700 w-1/4">번역자</label>
          <input type="text" id="translator" v-model="book.translator"
                  class="mt-1 block w-3/4 border border-gray-300 rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm">
        </div>
        <div class="flex items-center">
          <label for="publisher" class="block text-sm font-medium text-gray-700 w-1/4">출판사</label>
          <input type="text" id="publisher" v-model="book.publisher"
                  class="mt-1 block w-3/4 border border-gray-300 rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm">
        </div>
        <div class="flex items-center">
          <label for="purchaseDate" class="block text-sm font-medium text-gray-700 w-1/4">구입일</label>
          <input type="date" id="purchaseDate" v-model="book.purchasedate"
                  class="mt-1 block w-3/4 border border-gray-300 rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm">
        </div>
        <div class="flex items-center">
          <label for="purchaseLocation" class="block text-sm font-medium text-gray-700 w-1/4">구입처</label>
          <input type="text" id="purchaseLocation" v-model="book.purchaselocation"
                  class="mt-1 block w-3/4 border border-gray-300 rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm">
        </div>
        <div class="flex items-center">
          <label for="isbn" class="block text-sm font-medium text-gray-700 w-1/4">ISBN</label>
          <input type="text" id="isbn" v-model="book.isbn"
                  class="mt-1 block w-3/4 border border-gray-300 rounded-md shadow-sm py-2 px-3 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm">
        </div>
      </div>
      <div class="space-y-4">
        <div class="flex items-start">
          <label class="text-sm font-medium text-gray-700 mb-1 w-1/4">도서 커버</label>
          <div class="w-3/4">
            <div class="flex items-center justify-between mb-2">
              <span class="text-sm text-gray-500 truncate mr-2 flex-1">{{ selectedFileName || '선택된 파일 없음' }}</span>
              <button type="button" @click="openFileDialog" 
                      class="px-4 py-2 bg-blue-500 text-white rounded-md hover:bg-blue-600 transition duration-300 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
                파일 선택
              </button>
            </div>
            <div v-if="imagePreview" class="mt-2 border-2 border-gray-300 rounded-lg p-2">
              <img :src="imagePreview" alt="Book cover preview" class="max-w-full h-auto rounded-lg shadow-md">
            </div>
          </div>
        </div>
      </div>
      <div class="mt-6">
        <button type="submit"
                class="w-full flex justify-center py-2 px-4 border border-transparent rounded-md shadow-sm text-sm font-medium text-white bg-indigo-600 hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500">
          도서 수정
        </button>
      </div>
    </form>
  </div>
</div>
```

BookDetail.vue
```
<div v-if="book" class="max-w-4xl mx-auto p-6 bg-white shadow-lg rounded-lg mt-10 flex flex-col">
  <h1 class="text-3xl font-bold mb-6 text-gray-800">{{ book.title }}</h1>
  <div class="flex flex-col md:flex-row flex-grow">
    <div class="flex-1 pr-0 md:pr-6">
      <div class="mb-4">
        <p class="text-gray-600"><span class="font-semibold w-32 inline-block">저자:</span> {{ book.author }}</p>
        <p v-if="book.translator" class="text-gray-600"><span class="font-semibold w-32 inline-block">번역자:</span> {{ book.translator }}</p>
        <p v-if="book.publisher" class="text-gray-600"><span class="font-semibold w-32 inline-block">출판사:</span> {{ book.publisher }}</p>
        <p v-if="book.isbn" class="text-gray-600"><span class="font-semibold w-32 inline-block">ISBN:</span> {{ book.isbn }}</p>
        <p v-if="book.purchasedate" class="text-gray-600"><span class="font-semibold w-32 inline-block">구입일:</span> {{ book.purchasedate }}</p>
        <p v-if="book.purchaselocation" class="text-gray-600"><span class="font-semibold w-32 inline-block">구입처:</span> {{ book.purchaselocation }}</p>
      </div>
    </div>
    <div v-if="book.coverimage" class="mt-4">
      <img :src="coverImageUrl" alt="Book cover" class="max-w-xs rounded-lg shadow-md">
    </div>
  </div>
  <div class="flex justify-end space-x-4 mt-6 pt-4 border-t border-gray-200">
    <RouterLink 
      :to="{ name: 'edit-book', params: { id: book.id } }" 
      class="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600 transition duration-300">
      편집
    </RouterLink>
    <button 
      @click="showDeleteConfirm = true"
      class="px-4 py-2 bg-red-500 text-white rounded hover:bg-red-600 transition duration-300">
      삭제
    </button>
  </div>

  <!-- 삭제 확인 대화 상자 -->
  <div v-if="showDeleteConfirm" class="fixed inset-0 bg-gray-600 bg-opacity-50 overflow-y-auto h-full w-full flex items-center justify-center">
    <div class="bg-white p-5 rounded-lg shadow-xl max-w-sm mx-auto">
      <h3 class="text-lg font-bold mb-4">삭제 확인</h3>
      <p class="mb-4">정말로 이 책을 삭제하시겠습니까?</p>
      <div class="flex justify-end space-x-3">
        <button 
          @click="showDeleteConfirm = false"
          class="px-4 py-2 bg-gray-300 text-gray-800 rounded hover:bg-gray-400 transition duration-300">
          취소
        </button>
        <button 
          @click="deleteBook"
          class="px-4 py-2 bg-red-500 text-white rounded hover:bg-red-600 transition duration-300">
          삭제
        </button>
      </div>
    </div>
  </div>
  <!-- // 삭제 확인 -->
</div>
```