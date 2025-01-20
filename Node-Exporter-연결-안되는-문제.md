### ⚠️ `http://localhost:9100` 으로 접속이 안되는 문제

- `Node Exporter`는 기본적으로 9100번포트를 사용한다고 한다. 

host의 9100번 포트 상황
![Pasted image 20250116162817](https://github.com/user-attachments/assets/43fdb0b2-ff0b-469b-9ea3-c6df8b60709f)

- 호스트에서 9100포트를 확인해보면 아무것도 출력되지 않는다.

Node Exporter의 9100번 포트 상황
![Pasted image 20250116162904](https://github.com/user-attachments/assets/4bcb7327-ba6f-4bf5-9bed-d6b234f88d34)
- 반면에 `Node Exporter`컨테이너 내부에서는 9100번 포트가 열려 있는것을 확인할 수 있다.

### 원인

- docker로 `Node Exporter`를 띄울때 `--net="host"`옵션을 사용하면 호스트와 네트워크 스페이스를 공유하므로 9100번 포트가 열려있어아 하는데 열리지 않는 문제가 발생한거 같다. 

### 해결
- 포트 포워딩 방법을 사용하기로 했다.
```bash
docker run -d \
  -p 9100:9100 \
  --pid="host" \
  -v "/:/host:ro,rslave" \
  quay.io/prometheus/node-exporter:latest \
  --path.rootfs=/host
```
- `--net`방식을 사용하기 보다는 포트포워딩 방식을 사용
- `--net`옵션을 사용안해도 메트릭 데이터를 수집하는데에는 문제가 없다고한다.

![Pasted image 20250116163500](https://github.com/user-attachments/assets/332be57f-f32b-43c6-86bf-1ea47f9c5e91)

- `localhost:9100`으로 접속했을때 정상적으로 접속이 되는 것을 확인할 수 있다. 

