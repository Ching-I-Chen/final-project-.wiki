# 功能說明<br>
<資料庫文字轉換與存儲><br>
我們的工作分為兩個部分。首先，使用 gTTs.py 將資料庫中的文字（ex.一週的進度）轉換成 MP4 檔案。接著，利用 post_audio.py 將這些 MP4 檔案傳送到 whisper_server.py，將 MP4 轉換成 TXT 檔案，並將這些 TXT 檔案存放到 Docs 資料夾中。<br>

<語音錄製與處理><br>
另一部分是將語音通過 AMB82 錄入系統。這裡所錄製的內容為我們對AI助理的提問。當 RAG 收到來自 AMB82 的語音問題時，會經由 AI 模型處理並將回答回傳給 AMB82，完成整個互動流程。<br>
![image](https://github.com/Ching-I-Chen/final-project-/assets/162585440/8dd1ce3b-2178-4fb3-acd8-aced8282b0e5)