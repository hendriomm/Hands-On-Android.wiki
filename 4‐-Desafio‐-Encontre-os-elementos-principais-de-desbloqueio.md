# Relatório de Desenvolvimento - Tarefa 4 (Desafio)

**Objetivo:**  
Identificar o código fonte responsável pelo comportamento do grid 3x3 (senha padrão) no sistema Android e encontrar a linha que compara o desenho inserido com o padrão correto.

**Arquivo analisado:**  
`frameworks/base/packages/SystemUI/src/com/android/keyguard/KeyguardPatternViewController.java`

**Componentes principais identificados:**

1. **Classe Principal:**  
   `KeyguardPatternViewController` - Esta classe controla o comportamento da tela de desbloqueio por padrão (grid 3x3) no Android.

2. **Listener para o Padrão:**  
   `UnlockPatternListener` - Implementa a interface `LockPatternView.OnPatternListener` e gerencia os eventos relacionados ao desenho do padrão pelo usuário.

3. **Verificação do Padrão:**  
   A verificação do padrão inserido é realizada pelo método `onPatternDetected` dentro do `UnlockPatternListener`. 

**Código relevante:**

```java
private class UnlockPatternListener implements LockPatternView.OnPatternListener {
    @Override
    public void onPatternStart() {
        mLockPatternView.removeCallbacks(mCancelPatternRunnable);
        mMessageAreaController.setMessage("");
    }

    @Override
    public void onPatternCleared() {}

    @Override
    public void onPatternCellAdded(List<Cell> pattern) {
        getKeyguardSecurityCallback().userActivity();
        getKeyguardSecurityCallback().onUserInput();
    }

    @Override
    public void onPatternDetected(final List<LockPatternView.Cell> pattern) {
        mKeyguardUpdateMonitor.setCredentialAttempted();
        mLockPatternView.disableInput();
        if (mPendingLockCheck != null) {
            mPendingLockCheck.cancel(false);
        }

        final int userId = mSelectedUserInteractor.getSelectedUserId();
        if (pattern.size() < LockPatternUtils.MIN_PATTERN_REGISTER_FAIL) {
            if (pattern.size() == 1) {
                mFalsingCollector.updateFalseConfidence(FalsingClassifier.Result.falsed(
                        0.7, getClass().getSimpleName(), "empty pattern input"));
            }
            mLockPatternView.enableInput();
            onPatternChecked(userId, false, 0, false /* not valid - too short */);
            return;
        }

        mLatencyTracker.onActionStart(ACTION_CHECK_CREDENTIAL);
        mLatencyTracker.onActionStart(ACTION_CHECK_CREDENTIAL_UNLOCKED);
        mPendingLockCheck = LockPatternChecker.checkCredential(
            mLockPatternUtils,
            LockscreenCredential.createPattern(pattern),
            userId,
            new LockPatternChecker.OnCheckCallback() {
                @Override
                public void onEarlyMatched() {
                    mLatencyTracker.onActionEnd(ACTION_CHECK_CREDENTIAL);
                    onPatternChecked(userId, true /* matched */, 0 /* timeoutMs */, true /* isValidPattern */);
                }

                @Override
                public void onChecked(boolean matched, int timeoutMs) {
                    mLatencyTracker.onActionEnd(ACTION_CHECK_CREDENTIAL_UNLOCKED);
                    mLockPatternView.enableInput();
                    mPendingLockCheck = null;
                    if (!matched) {
                        onPatternChecked(userId, false /* matched */, timeoutMs, true /* isValidPattern */);
                    }
                }

                @Override
                public void onCancelled() {
                    mLatencyTracker.onActionEnd(ACTION_CHECK_CREDENTIAL_UNLOCKED);
                }
            });

        if (pattern.size() > MIN_PATTERN_BEFORE_POKE_WAKELOCK) {
            getKeyguardSecurityCallback().userActivity();
            getKeyguardSecurityCallback().onUserInput();
        }
    }

    private void onPatternChecked(int userId, boolean matched, int timeoutMs, boolean isValidPattern) {
        boolean dismissKeyguard = mSelectedUserInteractor.getSelectedUserId() == userId;
        if (matched) {
            getKeyguardSecurityCallback().reportUnlockAttempt(userId, true, 0);
            if (dismissKeyguard) {
                mLockPatternView.setDisplayMode(LockPatternView.DisplayMode.Correct);
                mLatencyTracker.onActionStart(LatencyTracker.ACTION_LOCKSCREEN_UNLOCK);
                getKeyguardSecurityCallback().dismiss(true, userId, SecurityMode.Pattern);
            }
        } else {
            mLockPatternView.setDisplayMode(LockPatternView.DisplayMode.Wrong);
            if (isValidPattern) {
                getKeyguardSecurityCallback().reportUnlockAttempt(userId, false, timeoutMs);
                if (timeoutMs > 0) {
                    long deadline = mLockPatternUtils.setLockoutAttemptDeadline(userId, timeoutMs);
                    handleAttemptLockout(deadline);
                }
            }
            if (timeoutMs == 0) {
                mMessageAreaController.setMessage(R.string.kg_wrong_pattern);
                mLockPatternView.postDelayed(mCancelPatternRunnable, PATTERN_CLEAR_TIMEOUT_MS);
            }
        }
    }
}
```

**Descrição da lógica de verificação:**

- O método `onPatternDetected` é chamado quando o usuário completa o desenho de um padrão. O padrão inserido é comparado com o padrão armazenado utilizando a classe `LockPatternChecker`.

- A chamada `LockPatternChecker.checkCredential` verifica se o padrão inserido (`LockscreenCredential.createPattern(pattern)`) corresponde ao padrão armazenado para o `userId` fornecido.

- A verificação do padrão é realizada de forma assíncrona e os resultados são manipulados nas callbacks `onEarlyMatched`, `onChecked` e `onCancelled` dentro da classe `LockPatternChecker.OnCheckCallback`.

- Se o padrão estiver correto (`matched == true`), o callback `onPatternChecked` é chamado com `matched` definido como `true`, e o dispositivo é desbloqueado. Caso contrário, a mensagem de erro é exibida e o usuário pode tentar novamente após um tempo de espera (`timeoutMs`).

**Conclusão:**
O código relevante para a definição do comportamento do grid 3x3 e a verificação do padrão inserido pelo usuário está na classe `KeyguardPatternViewController`, especificamente no `UnlockPatternListener`. A verificação do padrão ocorre na chamada `LockPatternChecker.checkCredential` dentro do método `onPatternDetected`.

# Alunos Responsáveis:

1. Eduardo Albuquerque
2. Hendrio Marques
3. Raquel Folz
4. Matheus Silva dos Santos
5. Mikael 