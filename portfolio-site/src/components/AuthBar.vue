<script setup>
import { useAuth } from '../stores/auth'
import { buildOAuthStartUrl } from '../lib/oauthStart'
import { MAIN_SITE_URL, PRICING_URL } from '../lib/siteLinks'

const {
  isAuthenticated,
  displayName,
  planLabel,
  loading,
  logout,
} = useAuth()

function handleGoogleLogin() {
  window.location.href = buildOAuthStartUrl('google')
}

async function handleLogout() {
  await logout()
}
</script>

<template>
  <div class="auth-bar">
    <a
      class="btn-auth main-link"
      :href="MAIN_SITE_URL"
      target="_blank"
      rel="noopener noreferrer"
    >主站</a>

    <div class="auth-bar__cluster">
      <template v-if="loading">
        <span class="user-pill">驗證中…</span>
      </template>
      <template v-else-if="isAuthenticated">
        <span class="auth-user" :title="displayName">
          <span class="auth-avatar" aria-hidden="true">{{ String(displayName || 'Q').slice(0, 1).toUpperCase() }}</span>
          <span class="auth-name">{{ displayName }}</span>
          <span class="plan-pill">{{ planLabel }}</span>
        </span>
        <a
          class="btn-auth subscribe"
          :href="PRICING_URL"
          target="_blank"
          rel="noopener noreferrer"
        >訂閱</a>
        <button type="button" class="btn-auth ghost" @click="handleLogout">登出</button>
      </template>
      <template v-else>
        <a
          class="btn-auth subscribe"
          :href="PRICING_URL"
          target="_blank"
          rel="noopener noreferrer"
        >訂閱</a>
        <button type="button" class="btn-auth google" @click="handleGoogleLogin">
          <svg class="g-icon" viewBox="0 0 24 24" aria-hidden="true">
            <path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/>
            <path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/>
            <path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"/>
            <path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/>
          </svg>
          <span class="login-label-full">Google 登入</span>
          <span class="login-label-short">登入</span>
        </button>
      </template>
    </div>
  </div>
</template>

<style scoped>
.auth-bar {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 10px;
  min-width: 0;
}

.auth-bar__cluster {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  min-width: 0;
}

.auth-user {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  max-width: 11.5rem;
  min-height: 34px;
  padding: 3px 8px 3px 3px;
  border: 1px solid rgba(212, 175, 110, 0.24);
  border-radius: 999px;
  background: linear-gradient(165deg, rgba(212, 175, 110, 0.1), rgba(8, 15, 28, 0.55));
  box-shadow: inset 0 1px 0 rgba(255, 248, 230, 0.08);
}

.auth-avatar {
  display: grid;
  place-items: center;
  width: 26px;
  height: 26px;
  flex: 0 0 26px;
  border-radius: 50%;
  background: linear-gradient(165deg, rgba(232, 201, 138, 0.92), rgba(201, 165, 106, 0.88));
  color: #1a1408;
  font-size: 0.7rem;
  font-weight: 900;
}

.auth-name {
  font-size: 0.8rem;
  color: #f4e6c4;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.plan-pill,
.user-pill {
  font-size: 0.66rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  padding: 0.16rem 0.42rem;
  border-radius: 999px;
  flex-shrink: 0;
}

.plan-pill {
  color: #1a1408;
  background: linear-gradient(135deg, #f0d9a8, #c9a56a);
}

.user-pill {
  border: 1px solid rgba(212, 175, 110, 0.28);
  background: rgba(8, 15, 28, 0.7);
  color: #f4e6c4;
  min-height: 34px;
  display: inline-flex;
  align-items: center;
}

a.btn-auth {
  text-decoration: none;
}

.btn-auth {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.35rem;
  padding: 0 12px;
  border-radius: 999px;
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  border: 1px solid transparent;
  cursor: pointer;
  background: transparent;
  color: #f4e6c4;
  min-height: 34px;
  white-space: nowrap;
}

.btn-auth.main-link {
  color: #c9a56a;
  border-color: rgba(212, 175, 110, 0.22);
  background: rgba(8, 15, 28, 0.35);
  padding-inline: 12px;
}

.btn-auth.main-link:hover {
  color: #f7edd4;
  border-color: rgba(212, 175, 110, 0.4);
}

.btn-auth.subscribe {
  background: linear-gradient(180deg, rgba(212, 175, 110, 0.18), rgba(212, 175, 110, 0.08));
  border-color: rgba(212, 175, 110, 0.42);
  color: #f0dfb8;
}

.btn-auth.subscribe:hover {
  background: rgba(212, 175, 110, 0.24);
  color: #f7edd4;
}

.btn-auth.ghost {
  border-color: rgba(212, 175, 110, 0.28);
  color: rgba(232, 201, 138, 0.82);
}

.btn-auth.ghost:hover {
  background: rgba(212, 175, 110, 0.1);
}

.btn-auth.google {
  background: #fff;
  border-color: rgba(212, 175, 110, 0.28);
  color: #1f2937;
}

.btn-auth.google:hover {
  background: #f8fafc;
}

.g-icon {
  width: 15px;
  height: 15px;
  flex-shrink: 0;
}

.login-label-short { display: none; }

@media (max-width: 767px) {
  .auth-bar {
    width: 100%;
    justify-content: space-between;
    gap: 8px;
  }

  .auth-bar__cluster {
    flex: 1 1 auto;
    justify-content: flex-end;
    min-width: 0;
  }

  .auth-user {
    max-width: min(9.5rem, 42vw);
  }

  .auth-name {
    font-size: 0.76rem;
  }

  .btn-auth {
    min-height: 36px;
    padding: 0 11px;
    font-size: 0.76rem;
  }

  .login-label-full { display: none; }
  .login-label-short { display: inline; }
}
</style>
