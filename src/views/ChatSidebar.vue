<template>
  <aside class="sidebar" :class="{ 'sidebar-open': isSidebarOpen, 'dark-mode': isDarkMode }">
    <div class="sidebar-header">
      <!-- Burger Menu -->
      <button class="menu-btn" @click="toggleProfile" :aria-label="'Profilni ochish'">
        <svg width="24" height="24" viewBox="0 0 24 24">
          <path fill="currentColor" d="M3 18h18v-2H3v2zm0-5h18v-2H3v2zm0-7v2h18V6H3z" />
        </svg>
      </button>

      <!-- Search Box -->
      <div class="search-box">
        <svg width="20" height="20" viewBox="0 0 24 24">
          <path fill="currentColor"
            d="M15.5 14h-.79l-.28-.27a6.5 6.5 0 0 0 1.48-5.34c-.47-2.78-2.79-5-5.59-5.34a6.505 6.505 0 0 0-7.27 7.27c.34 2.8 2.56 5.12 5.34 5.59a6.5 6.5 0 0 0 5.34-1.48l.27.28v.79l4.25 4.25c.41.41 1.08.41 1.49 0 .41-.41.41-1.08 0-1.49L15.5 14zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z" />
        </svg>
        <input type="text" placeholder="Username orqali qidirish..." :value="searchQuery" @input="handleSearchInput">
        <button v-if="searchQuery" class="clear-search" @click="clearSearch" :aria-label="'Qidiruvni tozalash'">
          <svg width="16" height="16" viewBox="0 0 24 24">
            <path fill="currentColor"
              d="M19 6.41L17.59 5 12 10.59 6.41 5 5 6.41 10.59 12 5 17.59 6.41 19 12 13.41 17.59 19 19 17.59 13.41 12z" />
          </svg>
        </button>
      </div>

      <!-- Dark Mode Toggle -->
      <button class="theme-toggle" @click="toggleTheme" :aria-label="isDarkMode ? 'Yorug\' rejim' : 'Qorong\'i rejim'">
        <svg v-if="!isDarkMode" width="20" height="20" viewBox="0 0 24 24">
          <path fill="currentColor" d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z" />
        </svg>
        <svg v-else width="20" height="20" viewBox="0 0 24 24">
          <path fill="currentColor"
            d="M12 7c-2.76 0-5 2.24-5 5s2.24 5 5 5 5-2.24 5-5-2.24-5-5-5zM2 13h2c.55 0 1-.45 1-1s-.45-1-1-1H2c-.55 0-1 .45-1 1s.45 1 1 1zm18 0h2c.55 0 1-.45 1-1s-.45-1-1-1h-2c-.55 0-1 .45-1 1s.45 1 1 1zM11 2v2c0 .55.45 1 1 1s1-.45 1-1V2c0-.55-.45-1-1-1s-1 .45-1 1zm0 18v2c0 .55.45 1 1 1s1-.45 1-1v-2c0-.55-.45-1-1-1s-1 .45-1 1zM5.99 4.58a.996.996 0 0 0-1.41 0 .996.996 0 0 0 0 1.41l1.06 1.06c.39.39 1.03.39 1.41 0s.39-1.03 0-1.41L5.99 4.58zm12.37 12.37a.996.996 0 0 0-1.41 0 .996.996 0 0 0 0 1.41l1.06 1.06c.39.39 1.03.39 1.41 0a.996.996 0 0 0 0-1.41l-1.06-1.06zm1.06-10.96a.996.996 0 0 0 0-1.41.996.996 0 0 0-1.41 0l-1.06 1.06c-.39.39-.39 1.03 0 1.41s1.03.39 1.41 0l1.06-1.06zM7.05 18.36a.996.996 0 0 0 0-1.41.996.996 0 0 0-1.41 0l-1.06 1.06c-.39.39-.39 1.03 0 1.41s1.03.39 1.41 0l1.06-1.06z" />
        </svg>
      </button>
    </div>

    <!-- Search Results -->
    <transition name="fade">
      <div v-if="searchQuery && searchResults.length > 0" class="search-results">
        <h4>Qidiruv natijalari ({{ searchResults.length }})</h4>
        <div v-for="user in searchResults" :key="user.email" class="search-result-item" @click="handleStartChat(user)">
          <div class="chat-avatar">
            <img v-if="user.photoURL" :src="user.photoURL" :alt="user.firstName" loading="lazy">
            <div v-else class="avatar-placeholder">{{ user.firstName[0] }}</div>
          </div>
          <div class="chat-info">
            <h4>{{ user.firstName }} {{ user.lastName }}</h4>
            <p>@{{ user.username }}</p>
          </div>
        </div>
      </div>
    </transition>

    <!-- No Results -->
    <transition name="fade">
      <div v-if="searchQuery && searchResults.length === 0 && !searching" class="no-results">
        <svg width="48" height="48" viewBox="0 0 24 24" style="opacity: 0.3; margin-bottom: 12px;">
          <path fill="currentColor"
            d="M15.5 14h-.79l-.28-.27a6.5 6.5 0 0 0 1.48-5.34c-.47-2.78-2.79-5-5.59-5.34a6.505 6.505 0 0 0-7.27 7.27c.34 2.8 2.56 5.12 5.34 5.59a6.5 6.5 0 0 0 5.34-1.48l.27.28v.79l4.25 4.25c.41.41 1.08.41 1.49 0 .41-.41.41-1.08 0-1.49L15.5 14zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z" />
        </svg>
        <p>Foydalanuvchi topilmadi</p>
      </div>
    </transition>

    <!-- Loading -->
    <transition name="fade">
      <div v-if="searching" class="search-loading">
        <div class="spinner"></div>
        <p>Qidirilmoqda...</p>
      </div>
    </transition>

    <!-- Chat List -->
    <transition name="fade">
      <div v-if="!searchQuery" class="chat-list">
        <div v-for="chat in chats" :key="chat.id" class="chat-item" :class="{ active: activeChat?.id === chat.id }"
          @click="handleSelectChat(chat)">
          <div class="chat-avatar">
            <img v-if="chat.avatar" :src="chat.avatar" :alt="chat.name" loading="lazy">
            <div v-else class="avatar-placeholder">{{ chat.name[0] }}</div>
            <div v-if="chat.isOnline" class="online-indicator"></div>
          </div>
          <div class="chat-info">
            <div class="chat-header">
              <h4>{{ chat.name }}</h4>
              <span class="chat-time">{{ chat.time }}</span>
            </div>
            <div class="chat-preview">
              <p>{{ truncateText(chat.lastMessage, 35) }}</p>
              <span v-if="chat.unread" class="unread-badge">{{ chat.unread }}</span>
            </div>
          </div>
        </div>
      </div>
    </transition>
  </aside>

  <!-- Profile Sidebar Overlay -->
  <transition name="fade">
    <div v-if="showProfile" class="profile-sidebar-overlay" @click="closeProfile"></div>
  </transition>

  <!-- Profile Sidebar -->
  <aside class="profile-sidebar" :class="{ 'profile-open': showProfile, 'dark-mode': isDarkMode }">
    <div class="profile-header">
      <button class="close-btn" @click="closeProfile" :aria-label="'Yopish'">
        <svg width="24" height="24" viewBox="0 0 24 24">
          <path fill="currentColor"
            d="M19 6.41L17.59 5 12 10.59 6.41 5 5 6.41 10.59 12 5 17.59 6.41 19 12 13.41 17.59 19 19 17.59 13.41 12z" />
        </svg>
      </button>
      <h3>Profil</h3>
    </div>

    <div class="profile-content">
      <div class="profile-avatar-large" @click="handleViewFullImage">
        <img v-if="currentUser?.photoURL" :src="currentUser.photoURL"
          :alt="`${currentUser.firstName} ${currentUser.lastName}`" class="profile-image" loading="lazy">
        <div v-else class="avatar-placeholder-large">
          {{ currentUser?.firstName?.[0] }}{{ currentUser?.lastName?.[0] }}
        </div>
        <div class="avatar-overlay">
          <svg width="32" height="32" viewBox="0 0 24 24">
            <path fill="white"
              d="M21 19V5c0-1.1-.9-2-2-2H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2zM8.5 13.5l2.5 3.01L14.5 12l4.5 6H5l3.5-4.5z" />
          </svg>
        </div>
      </div>

      <div class="profile-info">
        <h2>{{ currentUser?.firstName }} {{ currentUser?.lastName }}</h2>
        <p class="profile-username">@{{ currentUser?.username }}</p>
        <div class="profile-status">
          <span class="status-indicator online"></span>
          <span>Onlayn</span>
        </div>
      </div>

      <div class="profile-details">
        <div class="detail-item">
          <div class="detail-icon">
            <svg width="20" height="20" viewBox="0 0 24 24">
              <path fill="currentColor"
                d="M20 4H4c-1.1 0-1.99.9-1.99 2L2 18c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4l-8 5-8-5V6l8 5 8-5v2z" />
            </svg>
          </div>
          <div class="detail-content">
            <span class="detail-label">Email</span>
            <span class="detail-value">{{ currentUser?.email }}</span>
          </div>
        </div>

        <div class="detail-item" v-if="currentUser?.country">
          <div class="detail-icon">
            <svg width="20" height="20" viewBox="0 0 24 24">
              <path fill="currentColor"
                d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 17.93c-3.95-.49-7-3.85-7-7.93 0-.62.08-1.21.21-1.79L9 15v1c0 1.1.9 2 2 2v1.93zm6.9-2.54c-.26-.81-1-1.39-1.9-1.39h-1v-3c0-.55-.45-1-1-1H8v-2h2c.55 0 1-.45 1-1V7h2c1.1 0 2-.9 2-2v-.41c2.93 1.19 5 4.06 5 7.41 0 2.08-.8 3.97-2.1 5.39z" />
            </svg>
          </div>
          <div class="detail-content">
            <span class="detail-label">Davlat</span>
            <span class="detail-value">{{ currentUser.country }}</span>
          </div>
        </div>

        <div class="detail-item">
          <div class="detail-icon">
            <svg width="20" height="20" viewBox="0 0 24 24">
              <path fill="currentColor"
                d="M11 7h2v2h-2zm0 4h2v6h-2zm1-9C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8z" />
            </svg>
          </div>
          <div class="detail-content">
            <span class="detail-label">Bio</span>
            <span class="detail-value">{{ currentUser?.bio || 'Bio qo\'shilmagan' }}</span>
          </div>
        </div>
      </div>

      <div class="profile-actions">
        <button class="action-button" @click="handleEditProfile">
          <svg width="20" height="20" viewBox="0 0 24 24">
            <path fill="currentColor"
              d="M3 17.25V21h3.75L17.81 9.94l-3.75-3.75L3 17.25zM20.71 7.04a.996.996 0 0 0 0-1.41l-2.34-2.34a.996.996 0 0 0-1.41 0l-1.83 1.83 3.75 3.75 1.83-1.83z" />
          </svg>
          Profilni tahrirlash
        </button>

        <button class="action-button settings">
          <svg width="20" height="20" viewBox="0 0 24 24">
            <path fill="currentColor"
              d="M19.14 12.94c.04-.3.06-.61.06-.94 0-.32-.02-.64-.07-.94l2.03-1.58a.49.49 0 0 0 .12-.61l-1.92-3.32a.488.488 0 0 0-.59-.22l-2.39.96c-.5-.38-1.03-.7-1.62-.94l-.36-2.54a.484.484 0 0 0-.48-.41h-3.84c-.24 0-.43.17-.47.41l-.36 2.54c-.59.24-1.13.57-1.62.94l-2.39-.96c-.22-.08-.47 0-.59.22L2.74 8.87c-.12.21-.08.47.12.61l2.03 1.58c-.05.3-.09.63-.09.94s.02.64.07.94l-2.03 1.58a.49.49 0 0 0-.12.61l1.92 3.32c.12.22.37.29.59.22l2.39-.96c.5.38 1.03.7 1.62.94l.36 2.54c.05.24.24.41.48.41h3.84c.24 0 .44-.17.47-.41l.36-2.54c.59-.24 1.13-.56 1.62-.94l2.39.96c.22.08.47 0 .59-.22l1.92-3.32c.12-.22.07-.47-.12-.61l-2.01-1.58zM12 15.6c-1.98 0-3.6-1.62-3.6-3.6s1.62-3.6 3.6-3.6 3.6 1.62 3.6 3.6-1.62 3.6-3.6 3.6z" />
          </svg>
          Sozlamalar
        </button>

        <button class="action-button logout" @click="handleLogout">
          <svg width="20" height="20" viewBox="0 0 24 24">
            <path fill="currentColor"
              d="M17 7l-1.41 1.41L18.17 11H8v2h10.17l-2.58 2.58L17 17l5-5zM4 5h8V3H4c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h8v-2H4V5z" />
          </svg>
          Chiqish
        </button>
      </div>
    </div>
  </aside>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

const props = defineProps({
  isSidebarOpen: Boolean,
  searchQuery: String,
  searchResults: {
    type: Array,
    default: () => []
  },
  searching: Boolean,
  chats: {
    type: Array,
    default: () => []
  },
  activeChat: Object,
  currentUser: Object
})

const emit = defineEmits([
  'update:searchQuery',
  'start-chat',
  'select-chat',
  'view-full-image',
  'edit-profile',
  'logout'
])

// Local State
const showProfile = ref(false)
const isDarkMode = ref(false)

// Load theme from localStorage
const loadTheme = () => {
  const savedTheme = localStorage.getItem('theme')
  if (savedTheme === 'dark') {
    isDarkMode.value = true
    document.documentElement.classList.add('dark-mode')
  }
}

// Initialize theme on mount
loadTheme()

// Toggle Functions
const toggleProfile = () => {
  showProfile.value = !showProfile.value
}

const closeProfile = () => {
  showProfile.value = false
}

const toggleTheme = () => {
  isDarkMode.value = !isDarkMode.value;

  const mode = isDarkMode.value ? 'dark' : 'light';
  localStorage.setItem('theme', mode);

  document.documentElement.classList.toggle('dark-mode', mode === 'dark');
};



// Optimized Search Handler with Debounce
let searchTimeout = null
const handleSearchInput = (event) => {
  const value = event.target.value
  clearTimeout(searchTimeout)
  searchTimeout = setTimeout(() => {
    emit('update:searchQuery', value)
  }, 300) // 300ms debounce
}

const clearSearch = () => {
  emit('update:searchQuery', '')
}

// Optimized Event Handlers
const handleStartChat = (user) => {
  emit('start-chat', user)
}

const handleSelectChat = (chat) => {
  emit('select-chat', chat)
}

const handleViewFullImage = () => {
  emit('view-full-image')
}

const handleEditProfile = () => {
  emit('edit-profile')
  closeProfile()
}

const handleLogout = () => {
  emit('logout')
}

// Utility Function
const truncateText = (text, maxLength) => {
  if (!text) return ''
  return text.length > maxLength ? text.substring(0, maxLength) + '...' : text
}
</script>

<style >
/* CSS Variables for Theme System */

:root {
  --bg-primary: #ffffff;
  --bg-secondary: #f5f5f5;
  --bg-hover: #e8e8e8;
  --text-primary: #000000;
  --text-secondary: #000;
  --border-color: #e0e0e0;
  --shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  --accent: #0088cc;
  --accent-hover: #006699;
}

html.dark-mode {
  --bg-primary: #0e1621;
  --bg-secondary: #1a2332;
  --bg-hover: #242f42;
  --text-primary: #ffffff;
  --text-secondary: #6c747e;
  --border-color: #2d3748;
  --shadow: 0 2px 10px rgba(0, 0, 0, 0.5);
  --accent: #0088cc;
  --accent-hover: #00a0e9;
}



/* Global body text color fix */
body {
  color: var(--text-primary);
}

/* Sidebar */
.sidebar {
  width: 400px;
  height: 100vh;
  background: var(--bg-primary);
  border-right: 1px solid var(--border-color);
  display: flex;
  flex-direction: column;
  transition: all 0.3s ease;
  color: var(--text-primary) !important;
}

.sidebar-header {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 16px;
  border-bottom: 1px solid var(--border-color);
  background: var(--bg-primary);
}

.menu-btn,
.theme-toggle {
  background: none;
  border: none;
  color: var(--text-primary);
  cursor: pointer;
  padding: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  transition: all 0.2s;
}

.menu-btn:hover,
.theme-toggle:hover {
  background: var(--bg-hover);
}

.search-box {
  flex: 1;
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 14px;
  background: var(--bg-secondary);
  border-radius: 22px;
  border: 1px solid var(--border-color);
  transition: all 0.2s;
}

.search-box:focus-within {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(0, 136, 204, 0.1);
}

.search-box svg {
  color: var(--text-secondary);
  flex-shrink: 0;
}

.search-box input {
  flex: 1;
  border: none;
  background: none;
  outline: none;
  font-size: 14px;
  color: var(--text-primary) !important;
}

.search-box input::placeholder {
  color: var(--text-secondary);
}

.clear-search {
  background: none;
  border: none;
  color: var(--text-secondary);
  cursor: pointer;
  padding: 4px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: all 0.2s;
}

.clear-search:hover {
  background: var(--bg-hover);
  color: var(--text-primary);
}

/* Chat List */
.chat-list {
  flex: 1;
  overflow-y: auto;
  scrollbar-width: thin;
  scrollbar-color: var(--border-color) transparent;
}

.chat-list::-webkit-scrollbar {
  width: 6px;
}

.chat-list::-webkit-scrollbar-thumb {
  /* background: var(--border-color); */
  border-radius: 3px;
}

.chat-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 16px;
  cursor: pointer;
  border-bottom: 1px solid var(--border-color);
  transition: all 0.2s;
}

.chat-item:hover {
  background: var(--bg-hover);
}

.chat-item.active {
  background: var(--bg-secondary);
  border-left: 3px solid var(--accent);
}

.chat-avatar {
  position: relative;
  flex-shrink: 0;
}

.chat-avatar img,
.avatar-placeholder {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  object-fit: cover;
}

.avatar-placeholder {
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, var(--accent), #00a0e9);
  color: white;
  font-size: 20px;
  font-weight: 600;
}

.online-indicator {
  position: absolute;
  bottom: 2px;
  right: 2px;
  width: 12px;
  height: 12px;
  background: #10b981;
  border: 2px solid var(--bg-primary);
  border-radius: 50%;
}

.chat-info {
  flex: 1;
  min-width: 0;
}

.chat-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 4px;
}

.chat-header h4 {
  margin: 0;
  font-size: 15px;
  font-weight: 500;
  color: var(--text-primary) !important;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}



.chat-time {
  font-size: 12px;
  color: var(--text-secondary) !important;
  flex-shrink: 0;
}

.chat-preview {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.chat-preview p {
  margin: 0;
  font-size: 13px;
  color: var(--text-secondary) !important;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.unread-badge {
  background: var(--accent);
  color: white !important;
  padding: 2px 8px;
  border-radius: 12px;
  font-size: 11px;
  font-weight: 600;
  flex-shrink: 0;
  margin-left: 8px;
}

/* Search Results */
.search-results {
  padding: 16px;
  overflow-y: auto;
  flex: 1;
}

.search-results h4 {
  margin: 0 0 12px 0;
  font-size: 14px;
  color: var(--text-secondary) !important;
  font-weight: 500;
}

.search-result-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  cursor: pointer;
  border-radius: 8px;
  transition: all 0.2s;
}

.search-result-item:hover {
  background: var(--bg-hover);
}

.search-result-item .chat-info h4 {
  margin: 0;
  font-size: 15px;
  font-weight: 500;
  color: var(--text-primary) !important;
}

.search-result-item .chat-info p {
  margin: 4px 0 0 0;
  font-size: 13px;
  color: var(--text-secondary) !important;
}

/* Loading & No Results */
.search-loading,
.no-results {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  text-align: center;
  color: var(--text-secondary) !important;
}

.search-loading p,
.no-results p {
  color: var(--text-secondary) !important;
}

.spinner {
  width: 40px;
  height: 40px;
  border: 3px solid var(--border-color);
  border-top-color: var(--accent);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
  margin-bottom: 12px;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

/* Profile Sidebar */
.profile-sidebar-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  z-index: 998;
}

.profile-sidebar {
  position: fixed;
  top: 0;
  left: -400px;
  width: 400px;
  height: 100vh;
  background: var(--bg-primary);
  box-shadow: var(--shadow);
  transition: left 0.3s ease;
  z-index: 999;
  overflow-y: auto;
  color: var(--text-primary);
}

.profile-sidebar.profile-open {
  left: 0;
}

.profile-header {
  display: flex;
  align-items: center;
  padding: 20px;
  border-bottom: 1px solid var(--border-color);
  background: var(--accent);
  color: white;
}

.profile-header h3 {
  flex: 1;
  font-size: 20px;
  font-weight: 600;
  margin: 0;
  text-align: center;
  color: white !important;
}

.close-btn {
  background: none;
  border: none;
  color: white !important;
  cursor: pointer;
  padding: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: background 0.2s;
}

.close-btn:hover {
  background: rgba(255, 255, 255, 0.1);
}

.profile-content {
  padding: 30px 20px;
}

.profile-avatar-large {
  position: relative;
  width: 150px;
  height: 150px;
  margin: 0 auto 20px;
  cursor: pointer;
  overflow: hidden;
  border-radius: 50%;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  transition: transform 0.3s;
}

.profile-avatar-large:hover {
  transform: scale(1.05);
}

.profile-avatar-large:hover .avatar-overlay {
  opacity: 1;
}

.profile-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.avatar-placeholder-large {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, var(--accent), #00a0e9);
  color: white !important;
  font-size: 60px;
  font-weight: 600;
}

.avatar-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s;
}

.profile-info {
  text-align: center;
  margin-bottom: 30px;
}

.profile-info h2 {
  font-size: 24px;
  font-weight: 600;
  margin: 0 0 8px 0;
  color: var(--text-primary) !important;
}

.profile-username {
  font-size: 16px;
  color: var(--accent) !important;
  margin: 0 0 12px 0;
}

.profile-status {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  background: var(--bg-secondary);
  border-radius: 20px;
  font-size: 14px;
  color: var(--text-secondary) !important;
}

.profile-status span {
  color: var(--text-secondary) !important;
}

.status-indicator {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #10b981;
}

.status-indicator.online {
  animation: pulse 2s infinite;
}

@keyframes pulse {

  0%,
  100% {
    opacity: 1;
  }

  50% {
    opacity: 0.5;
  }
}

.profile-details {
  margin-bottom: 30px;
}

.detail-item {
  display: flex;
  align-items: flex-start;
  padding: 16px;
  border-bottom: 1px solid var(--border-color);
  gap: 15px;
  transition: background 0.2s;
}

.detail-item:hover {
  background: var(--bg-secondary);
}

.detail-item:last-child {
  border-bottom: none;
}

.detail-icon {
  width: 44px;
  height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--bg-secondary);
  border-radius: 50%;
  flex-shrink: 0;
  color: var(--accent) !important;
}

.detail-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.detail-label {
  font-size: 13px;
  color: var(--text-secondary) !important;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.detail-value {
  font-size: 16px;
  color: var(--text-primary) !important;
  word-break: break-word;
  line-height: 1.4;
}

.profile-actions {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.action-button {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 14px 20px;
  border: none;
  border-radius: 12px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
  background: var(--accent);
  color: white !important;
}

.action-button:hover {
  background: var(--accent-hover);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 136, 204, 0.3);
}

.action-button.settings {
  background: #6366f1;
  color: white !important;
}

.action-button.settings:hover {
  background: #4f46e5;
}

.action-button.logout {
  background: #dc3545;
  color: white !important;
}

.action-button.logout:hover {
  background: #c82333;
}

/* Transitions */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* Responsive Design */
@media (max-width: 768px) {
  .sidebar {
    width: 100%;
    max-width: 380px;
  }

  .profile-sidebar {
    width: 90%;
    max-width: 380px;
    left: -90%;
  }

  .profile-avatar-large {
    width: 120px;
    height: 120px;
  }

  .avatar-placeholder-large {
    font-size: 48px;
  }

  .profile-info h2 {
    font-size: 20px;
  }
}

@media (max-width: 480px) {
  .sidebar-header {
    padding: 12px;
    gap: 8px;
  }

  .search-box {
    padding: 8px 12px;
  }

  .search-box input {
    font-size: 13px;
  }

  .chat-item {
    padding: 10px 12px;
  }

  .chat-avatar img,
  .avatar-placeholder {
    width: 44px;
    height: 44px;
  }

  .avatar-placeholder {
    font-size: 18px;
  }

  .chat-header h4 {
    font-size: 14px;
  }

  .chat-preview p {
    font-size: 12px;
  }

  .profile-content {
    padding: 20px 16px;
  }

  .action-button {
    padding: 12px 16px;
    font-size: 14px;
  }
}

/* Accessibility */
@media (prefers-reduced-motion: reduce) {

  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}

/* Print Styles */
@media print {

  .sidebar,
  .profile-sidebar,
  .profile-sidebar-overlay {
    display: none;
  }
}

/* Scrollbar Styling */
.profile-sidebar::-webkit-scrollbar {
  width: 6px;
}

.profile-sidebar::-webkit-scrollbar-track {
  background: var(--bg-secondary);
}

.profile-sidebar::-webkit-scrollbar-thumb {
  background: var(--border-color);
  border-radius: 3px;
}

.profile-sidebar::-webkit-scrollbar-thumb:hover {
  background: var(--text-secondary);
}

/* Focus Styles for Accessibility */
button:focus-visible,
input:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}

/* Selection Styles */
::selection {
  background: var(--accent);
  color: white;
}

/* Dark Mode specific adjustments */
.dark-mode .chat-item.active {
  background: var(--bg-hover);
}

.dark-mode .search-box {
  background: var(--bg-hover);
}

.dark-mode .detail-icon {
  background: var(--bg-hover);
}

.dark-mode .profile-status {
  background: var(--bg-hover);
}

/* Loading Animation Enhancement */
.search-loading p {
  animation: fadeInOut 1.5s infinite;
}

@keyframes fadeInOut {

  0%,
  100% {
    opacity: 0.5;
  }

  50% {
    opacity: 1;
  }
}
</style>