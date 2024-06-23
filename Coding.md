# 程式執行

<語音轉文字><br>
首先，我們使用 whisper_server 和 post_audio 來進行語音轉文字的操作。這一步驟會將語音內容轉換成文字，並通過修改 post_audio 本來僅顯示文字的功能，將生成的文字變成文件保存到 Docs 資料夾中，以供後續的 RAG 檢索。<br>

<使用 Visual Studio Code 執行><br>
在 Visual Studio Code 中，我們利用裡面分割終端機的功能，以同時運行服務端和輸入端程序。一開始，運行 whisper_server 和 post_audio 來將語音轉換為文字。然後，我們運行 AmebaPro2_Whisper_LlamaIndex_RAG_server 和 RecordMP4_HTTP_Post_Audio_TFTLCD，並在電腦終端機上啟動 AmebaPro2_Whisper_LlamaIndex_RAG_server 作為服務端。<br>

<網絡連線問題及解決方法><br>
直接執行 Arduino 可能會遇到一些網絡連線問題。為了解決這些問題，我們將電腦和 amb82 連接到同一個手機熱點 WiFi。其他連線方法可能會引發連線問題，因此建議使用相同的熱點 WiFi。<br>

<遠程連線與文字回傳><br>
除了運行 AmebaPro2_Whisper_LlamaIndex_RAG_server，電腦還需要運行 ngrok 來確保網址運行成功，以確保文字能夠順利回傳到 amb82 的 TFTLCD 上。這樣一來，整個流程才能順利進行並確保所有數據的正確傳遞。<br>
![image](https://github.com/Ching-I-Chen/final-project-/assets/162585440/8dd1ce3b-2178-4fb3-acd8-aced8282b0e5)

