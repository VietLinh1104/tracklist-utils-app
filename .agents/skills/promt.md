Trong repo tracklist-utils-app, file src/player/PlayerProvider.jsx có bug: khi 1 track tự phát hết và chuyển sang track kế tiếp (không bấm Next), Media Session trên iOS lock screen không đổi tên bài, thanh tiến trình kẹt ở cuối (vd 2:44 / -0:00). Bấm Next thì bình thường.

Nguyên nhân: trong onTimeUpdate, sau setCurIdx(i) thì gọi updatePositionState() ngay, nhưng hàm này đọc stateRef.current.curIdx (chưa cập nhật vì React chưa render lại), nên tính position/duration theo track CŨ (elapsed bị clamp = duration).

Yêu cầu:
1. Sửa updatePositionState để nhận tham số tuỳ chọn trackOverride (track object). Nếu có thì dùng track đó thay vì tracks[curIdx] trong stateRef.
2. Trong onTimeUpdate, khi i !== curIdx: cập nhật đồng bộ stateRef.current.curIdx = i (và gọi setCurIdx(i)), gọi updateMediaMetadata(mix, tracks[i]) rồi updatePositionState(tracks[i]).
3. Làm tương tự trong next() và prev(): truyền track đích vào updatePositionState và cập nhật stateRef.current.curIdx ngay.
4. Giữ nguyên các logic khác (repeat, onEnded, seek...). Không đổi API ngoài.
5. Chạy lint/build.
6. Commit message: "fix: update iOS media session metadata and position on auto track change"