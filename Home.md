Welcome to the go-game-server wiki!

# 二进制数据传输,restful api
    encoding/binary

# 服务端数据解析
    conn.deviceType = string(data[4:4+deviceTypeLen])
    conn.openId = string(data[4+deviceTypeLen:4+deviceTypeLen + openIdLen])
    conn.accessToken = data[4+deviceTypeLen + openIdLen:]
    conn.dbRequest = true