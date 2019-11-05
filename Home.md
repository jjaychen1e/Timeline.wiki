 # axios GET API:
1. 在网页第一次打开时

      调用 ` get('/InitialTimelineItems')`，无参数。服务器返回初始的 $N$ 条数据. 可以选择 $N$ 为$10$.

      <u>另一种做法</u>可能是服务器接受一个参数，由前端决定应该返回多少条初始数据.

   ```javascript
   axios
     .get('http://127.0.0.1:8081/InitialTimelineItems',{
     params: {
       count: 10
     }
   })
   ```

  <u>Which one is better?</u>

2. 在请求新的数据时

   `type` 为 $0$ 代表获取最新数据（对应地，为 $1$ 代表获取更早的数据）.

   `id` 代表目前网页中最新数据的 $id$, 所以服务器应该返回<u>所有</u> $id$ 大于 $24$ 的记录.

   ```javascript
     axios
       .get('http://127.0.0.1:8081/TimelineItems',{
       params: {
         type: 0,
         id: 24,
         count: -1
       }
     })
   ```

3. 在请求更早的数据时

      `type` 为 $1$ 代表获取更早的数据.

      `id` 代表目前网页中最早数据的 $id$, 所以服务器应该返回 $N$ 条 $id$ 小于 $24$ 的记录. 可以选择 $N$ 为 $5$.

      ```javascript
        axios
          .get('http://127.0.0.1:8081/TimelineItems',{
          params: {
            type: 1,
            id: 24
          }
        })
      ```

   <u>另一种做法</u>可能是服务器接收一个参数，由前端决定应该返回多少条初始数据.

   ```javascript
    axios
      .get('http://127.0.0.1:8081/TimelineItems',{
      params: {
        type: 1,
        id: 24,
        count: 5
      }
    })
   ```
   
   <u>Which one is better?</u>

4. 在上传新的Item时：

   采用POST请求，传递参数为：`userName`, `title`, `text`, `file`

   请求URL为：`http://127.0.0.1:8081/uploadItem`
