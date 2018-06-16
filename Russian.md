FlexibleLogin version: 0.17

Contributor(s): SanyaFox



***
```HOCON
`# When an account already exists, and therefore cannot be created.
accountAlreadyExists {
    color="dark_red"
    text="Аккаунт уже существует"
}
# When the player successfully created his/her account.
accountCreated {
    color="dark_green"
    text="Аккаунт создан"
}
# When an account was successfully deleted
accountDelete {
    arguments {
        account {
            optional=true
        }
    }
    closeArg="}"
    content {
        color=yellow
        extra=[
            {
                text="Удаленная учетная запись "
            },
            {
                text="{account}"
            },
            {
                text="!"
            }
        ]
        text=""
    }
    openArg="{"
    options {
        closeArg="}"
        openArg="{"
    }
}
# When a player's account does not exist.
accountNotFound {
    color="dark_red"
    text="Аккаунт не найден"
}
# When the account does not exist on the account database.
accountNotLoaded {
    color="dark_green"
    text="Ваша учетная запись не может быть загружена."
}
# If the player is logged in, it is then pointless to use the forgot password command
alreadyLoggedIn {
    color="dark_red"
    text="Вы уже вошли в!"
}
# Another player with the same name tried to join the server while that player is still online
alreadyOnline {
    color="dark_green"
    text="Вы уже зарегистрированы?"
}
# Message if the player changed his account password successfully
changePassword {
    color="dark_green"
    text="Вы успешно изменили пароль"
}
# If email recovery is not enabled
emailNotEnabled {
    color="dark_green"
    text="Восстановление электронной почты не включено."
}
# When the player successfully used the set email command and set his/her email.
emailSet {
    color="dark_green"
    text="Ваш адрес электронной почты был установлен."
}
# When an unexpected error occurs. (Should not happen)
errorExecutingCommand {
    color="dark_red"
    text="Ошибка при выполнении команды, см. Консоль."
}
# Force register failed because the player is online
forceRegisterOnline {
    color="dark_green"
    text="Не удается заставить проигрыватель. Этот игрок онлайн"
}
# Successfull force registered an account
forceRegisterSuccess {
    color="dark_green"
    text="Успех форсированного регистра"
}
# When a player enters an incorrect password.
incorrectPassword {
    color="dark_red"
    text="Incorrect password"
}
# Kick message if the case sensitive compare between the already registered and the joining player failed
invalidCase {
    arguments {
        username {
            optional=true
        }
    }
    closeArg="}"
    content {
        color=yellow
        extra=[
            {
                text="Неверное имя пользователя. Присоединяйтесь "
            },
            {
                text="{username}"
            },
            {
                text="!"
            }
        ]
        text=""
    }
    openArg="{"
    options {
        closeArg="}"
        openArg="{"
    }
}
# When a player joined with a non Mojang valid username
invalidUsername {
    color="dark_red"
    text="Недопустимое имя пользователя - выберите символы a-z, A-Z, 0-9 и длину от 2 до 16"
}
# When the player is auto logged in by using the same ip as the last login
ipAutoLogin {
    color="dark_green"
    text="Автоматический вход в систему"
}
# When a secret-key is created (header).
keyGenerated {
    arguments {
        code {
            optional=false
        }
    }
    closeArg="}"
    content {
        color=yellow
        extra=[
            {
                text="Создан SecretKey: "
            },
            {
                text="{code}"
            }
        ]
        text=""
    }
    openArg="{"
    options {
        closeArg="}"
        openArg="{"
    }
}
# Kick message if the case sensitive compare between the already registered and the joining player failed
lastOnline {
    arguments {
        time {
            optional=false
        }
        username {
            optional=true
        }
    }
    closeArg="}"
    content {
        color=yellow
        extra=[
            {
                text="Account: "
            },
            {
                text="{username}"
            },
            {
                text=" был в онлайне "
            },
            {
                text="{time}"
            }
        ]
        text=""
    }
    openArg="{"
    options {
        closeArg="}"
        openArg="{"
    }
}
# When a player successfully logs in.
loggedIn {
    color="dark_green"
    text="Вы авторизовались!"
}
# Whe the player successfully logs out of his/her account.
loggedOut {
    color="dark_green"
    text="Вы вышли."
}
# When the recovery email was sent!
mailSent {
    color="dark_green"
    text="Письмо отправлено"
}
# User reached max attempts
maxAttempts {
    color="dark_red"
    text="Вы ввели слишком много раз неправильный пароль"
}
# User reached the max ip registrations
maxIpReg {
    color="dark_red"
    text="Вы достигли максимального количества регистраций для этого ip-адреса"
}
# When the player enters an email that does not exist.
notEmail {
    color="dark_red"
    text="Вы ввели неверный адрес электронной почты!"
}
# When the player is not logged in of his/her account.
notLoggedIn {
    color="dark_red"
    text="Не авторизирован. Тип /login для входа в систему"
}
# When the player is not logged in of his/her account.
notRegistered {
    color="dark_red"
    text="Не зарегистрирован. Введите /register для регистрации"
}
# Admin reloaded the plugin
onReload {
    color="dark_green"
    text="Успешный перезагруженный плагин"
}
# When a non-player (i.e. Console, Command Block) tries to do a player only action.
playersOnly {
    color="dark_red"
    text="Только игроки могут это сделать!"
}
# When the user tries to execute a protected command if command only protection is enabled
protectedCommand {
    color="dark_red"
    text="Эта команда защищена. Пожалуйста, войдите"
}
# When a player registered using TOTP and the code can be scanned by clicking on it
scanQr {
    color=yellow
    text="Нажмите здесь, чтобы отсканировать QR-код"
}
# Kick message if the player doesn't logged during the configured time out seconds
timeoutReason {
    color="dark_red"
    text="Таймаут входа"
}
# Message if the player has to register with a longer password
tooShortPassword {
    color="dark_green"
    text="Ваш пароль слишком короткий"
}
# When totp is not enabled.
totpNotEnabled {
    color="dark_red"
    text="Totp не включен. Вам нужно ввести два пароля."
}
# When the player did not or forgot to submit an email address used to recover a password.
uncommittedEmailAddress {
    color="dark_red"
    text="Вы не представили адрес электронной почты!"
}
# When the two passwords typed do not match each other.
unequalPasswords {
    color="dark_red"
    text="Пароли не равны."
}
# When the unregister process failed.
unregisterFailed {
    color="dark_red"
    text="Ваш запрос не является ни именем игрока, ни uuid."
}
# If unregistered player shouldn't join the server
unregisteredKick {
    color="dark_green"
    text="Вы не можете подключиться, потому что вам нужно зарегистрироваться на веб-сайте."
}
`