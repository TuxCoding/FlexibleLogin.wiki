### 新版本FlexibleLogin的语言文件（Language files for the new version of FlexibleLogin）
译者：CJYKK

***
```HOCON
# Visit: https://github.com/games647/FlexibleLogin/wiki for community given templates

# When an account already exists, and therefore cannot be created.
accountAlreadyExists {
    color = "dark_red"
    text = "账户已存在"
}
# When the player successfully created his/her account.
accountCreated {
    color = "dark_green"
    text = "注册成功"
}
# When an account was successfully deleted
accountDelete {
    arguments {
        account {
            optional = true
        }
    }
    closeArg = "}"
    content {
        color = yellow
        extra = [
            {
                text = "已删除"
            },
            {
                text = "{account}"
            },
            {
                text = "的账户！"
            }
        ]
        text = ""
    }
    openArg = "{"
    options {
        closeArg = "}"
        openArg = "{"
    }
}
# When a player's account does not exist.
accountNotFound {
    color = "dark_red"
    text = "未找到账户"
}
# When the account does not exist on the account database.
accountNotLoaded {
    color = "dark_green"
    text = "无法加载你的账户"
}
# Result message for the accounts admin command
accountsList {
    arguments {
        accounts {
            optional = false
        }
        username {
            optional = true
        }
    }
    closeArg = "}"
    content {
        color = "dark_green"
        extra = [
            {
                text = "{username}"
            },
            {
                text = "的账户列表："
            },
            {
                text = "{accounts}"
            }
        ]
        text = ""
    }
    openArg = "{"
    options {
        closeArg = "}"
        openArg = "{"
    }
}
# When an accounts list is empty
accountsListEmpty {
    color = "dark_red"
    text = "没有账户"
}
# When an account hasn't IP in database
accountsListNoIP {
    color = "dark_red"
    text = "该账户没有被玩过"
}
# If the player is logged in, it is then pointless to use the forgot password command
alreadyLoggedIn {
    color = "dark_red"
    text = "你已经登录了！"
}
# Another player with the same name tried to join the server while that player is still online
alreadyOnline {
    color = "dark_green"
    text = "你已经在线了"
}
# Message if the player changed his account password successfully
changePassword {
    color = "dark_green"
    text = "密码已更改"
}
# If email recovery is not enabled
emailNotEnabled {
    color = "dark_green"
    text = "未启用邮件恢复功能"
}
# When the player successfully used the set email command and set his/her email.
emailSet {
    color = "dark_green"
    text = "邮箱已设置"
}
# When an unexpected error occurs. (Should not happen)
errorExecutingCommand {
    color = "dark_red"
    text = "执行命令时出错，请查看控制台"
}
# Force login failed because the player is logged in
forceLoginAlreadyLoggedIn {
    color = "dark_green"
    text = "无法强制登录玩家。该玩家已经登录过了"
}
# Force login failed because the player is offline
forceLoginOffline {
    color = "dark_green"
    text = "无法强制登录玩家。该玩家不在线"
}
# Successful force logged an account
forceLoginSuccess {
    color = "dark_green"
    text = "强制登录成功"
}
# Force register failed because the player is online
forceRegisterOnline {
    color = "dark_green"
    text = "无法强制注册玩家。该玩家已在线"
}
# Successful force registered an account
forceRegisterSuccess {
    color = "dark_green"
    text = "强制注册成功"
}
# When a player enters an incorrect password.
incorrectPassword {
    color = "dark_red"
    text = "密码错误"
}
# Kick message if the case sensitive compare between the already registered and the joining player failed
invalidCase {
    arguments {
        username {
            optional = true
        }
    }
    closeArg = "}"
    content {
        color = yellow
        extra = [
            {
                text = "错误的玩家名。请使用"
            },
            {
                text = "{username}"
            },
            {
                text = "加入！"
            }
        ]
        text = ""
    }
    openArg = "{"
    options {
        closeArg = "}"
        openArg = "{"
    }
}
# When a player joined with a non Mojang valid username
invalidUsername {
    color = "dark_red"
    text = "无效的用户名 - 我们只允许a-z，A-Z，0-9并且长度在2-16个字之间"
}
# When the player is auto logged in by using the same ip as the last login
ipAutoLogin {
    color = "dark_green"
    text = "已自动登录"
}
# When a secret-key is created (header).
keyGenerated {
    arguments {
        code {
            optional = false
        }
    }
    closeArg = "}"
    content {
        color = yellow
        extra = [
            {
                text = "SecretKey generated: "
            },
            {
                text = "{code}"
            }
        ]
        hoverEvent {
            action = "show_text"
            value {
                color = "dark_green"
                text = "Representation: Base32 \nHashFunction: HmacSHA512 \nDigits: 6 \nWindow size: 3 \nTime frame: 1000000ms"
            }
        }
        text = ""
    }
    openArg = "{"
    options {
        closeArg = "}"
        openArg = "{"
    }
}
# Result message for the last login admin command
lastOnline {
    arguments {
        time {
            optional = false
        }
        username {
            optional = true
        }
    }
    closeArg = "}"
    content {
        color = yellow
        extra = [
            {
                text = "玩家"
            },
            {
                text = "{username}"
            },
            {
                text = "最后在线于"
            },
            {
                text = "{time}"
            }
        ]
        text = ""
    }
    openArg = "{"
    options {
        closeArg = "}"
        openArg = "{"
    }
}
# When a player successfully logs in.
loggedIn {
    color = "dark_green"
    text = "已成功登录"
}
# Whe the player successfully logs out of his/her account.
loggedOut {
    color = "dark_green"
    text = "退出登录成功"
}
# When the recovery email was sent!
mailSent {
    color = "dark_green"
    text = "邮件已发送"
}
# User reached max attempts
maxAttempts {
    color = "dark_red"
    text = "你输入了太多次错误的密码"
}
# User reached the max ip registrations
maxIpReg {
    color = "dark_red"
    text = "已超过这个IP地址的最大注册量"
}
# When the player enters an email that does not exist.
notEmail {
    color = "dark_red"
    text = "你输入了一个无效的电子邮件！"
}
# When the player is not logged in of his/her account.
notLoggedIn {
    clickEvent {
        action = "suggest_command"
        value = "/login "
    }
    color = "dark_red"
    text = "未登录。请使用“/login <密码>”来登录"
}
# When the player not registered an account.
notRegistered {
    clickEvent {
        action = "suggest_command"
        value = "/register "
    }
    color = "dark_red"
    text = "未注册。请使用“/register <密码> <确认密码>”来注册"
}
# Admin reloaded the plugin
onReload {
    color = "dark_green"
    text = "已成功重载插件"
}
# When a non-player (i.e. Console, Command Block) tries to do a player only action.
playersOnly {
    color = "dark_red"
    text = "只有玩家才可以这么做"
}
# When the user tries to execute a protected command if command only protection is enabled
protectedCommand {
    color = "dark_red"
    text = "该命令已被保护。请先登录"
}
# When a player registered using TOTP and the code can be scanned by clicking on it
scanQr {
    color = yellow
    text = "点击这里来扫描二维码"
}
# Account storage was deleted by admin command
tableCleared {
    color = "dark_green"
    text = "数据库已清空"
}
# Kick message if the player doesn't logged during the configured time out seconds
timeoutReason {
    color = "dark_red"
    text = "登录超时"
}
# Message if the player has to register with a longer password
tooShortPassword {
    color = "dark_green"
    text = "你的密码太短了"
}
# When totp is not enabled.
totpNotEnabled {
    color = "dark_red"
    text = "Totp没有启用。你必须输入两个密码。"
}
# When the player did not or forgot to submit an email address used to recover a password.
uncommittedEmailAddress {
    color = "dark_red"
    text = "你没有提交邮箱地址！"
}
# When the two passwords typed do not match each other.
unequalPasswords {
    color = "dark_red"
    text = "密码不相等"
}
# If unregistered player shouldn't join the server
unregisteredKick {
    color = "dark_green"
    text = "你无法连接，因为你必须在网站上注册。"
}

```