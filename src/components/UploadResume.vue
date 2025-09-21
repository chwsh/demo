<template>
  <div class="page-container">
    <div class="left-section">
      <div class="text-content">
        <h1>Finish!</h1>
        <h2>Upload Your Resume</h2>
        <p>
          Upload your resume, the platform will help you parse and optimize, you<br>
          can also skip this step
        </p>
      </div>
      <div class="illustration">
        <img src="/public/cat.png" alt="Resume upload illustration" />
      </div>
    </div>
    <div class="right-section card">
      <h3>Upload file</h3>
      <div class="upload-area">
        <div class="upload-icon">
          <img src="/public/cloud.png" alt="Upload cloud icon" class="cloud-icon" />
        </div>
        <p>
          Drag your resume file to this area, or click on the area to select<br>
          the appropriate file to upload
        </p>
      </div>
      <div class="buttons">
        <button class="btn last-step">Last step</button>
        <button class="btn finish-step">Finish</button>
      </div>
      <div class="step-indicator">
        <div class="step active"><span class="step-content">&#10003;</span></div>
        <div class="step active"><span class="step-content">&#10003;</span></div>
        <div class="step current"><span class="step-content">3</span></div>
      </div>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.page-container {
  display: flex;
  justify-content: space-between;
  height: 100vh;
  width: 100vw;
  background-color: #F8FBF9;
  box-sizing: border-box;
  align-items: flex-start;
  overflow: hidden;
}

.left-section {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  padding-left: 100px;
  width: 50%;
  height: 100%;
  position: relative;
}

.text-content {
  position: relative;
  margin-top: 124px;
}

.text-content h1 {
  font-family: "Inter", sans-serif;
  font-size: 48px;
  font-weight: 700;
  line-height: 57.6px;
  color: #000000;
  margin-bottom: 8px;
}

.text-content h2 {
  font-family: "SF Pro Display", sans-serif;
  font-size: 40px;
  font-weight: 700;
  line-height: 48px;
  color: #000000;
  margin-top: 0;
  margin-bottom: 20px;
}

.text-content p {
  font-family: "SF Pro Display", sans-serif;
  font-size: 18px;
  font-weight: 400;
  line-height: 27px;
  color: #667085;
}

.illustration {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: auto;
  display: flex;
  justify-content: flex-start;
  align-items: flex-end;
  padding-left: 100px;
}

.illustration img {
  width: 521px;
  height: 457px;
  object-fit: contain;
  object-position: bottom left;
}

.right-section {
  width: 50%;
  max-width: 900px;
  height: 700px;
  background-color: #ffffff;
  border-radius: 16px;
  box-shadow: 0px 4px 20px rgba(0, 0, 0, 0.05);
  padding: 40px;
  margin: 100px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  align-items: center;
}

.right-section h3 {
  font-family: "SF Pro Display", sans-serif;
  font-size: 24px;
  font-weight: 600;
  line-height: 32px;
  color: #101828;
  text-align: left;
  width: 100%;
  margin-bottom: 32px;
}

.upload-area {
  border: 1px dashed #D0D5DD;
  border-radius: 12px;
  background: #F9FAFB;
  padding: 32px;
  text-align: center;
  cursor: pointer;
  width: 100%;
  max-width: 650px;
  height: 400px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  margin-bottom: 40px;
}

.upload-area:hover {
  background-color: #e6e6e6;
}

.upload-icon .cloud-icon {
  width: 48px;
  height: 48px;
  margin-bottom: 16px;
  object-fit: contain;
}

.upload-area p {
  font-family: "SF Pro Display", sans-serif;
  font-size: 16px;
  font-weight: 400;
  line-height: 24px;
  color: #475467;
}

.buttons {
  display: flex;
  gap: 12px;
  width: 100%;
  justify-content: center;
  margin-bottom: 40px;
}

.btn {
  width: 272px;
  height: 67px;
  padding: 12px 20px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-family: "SF Pro Display", sans-serif;
  font-size: 16px;
  font-weight: 600;
  line-height: 24px;
  transition: background-color 0.3s ease;
}

.btn.last-step {
  background-color: #75ACFF;
  color: #ffffff;
  border: 1px solid #D0D5DD;
  box-shadow: 0px 1px 2px rgba(16, 24, 40, 0.05);
}

.btn.last-step:hover {
  background-color: #F9FAFB;
}

.btn.finish-step {
  background-color: #1B5AFF;
  color: #ffffff;
  border: 1px solid #1B5AFF;
  box-shadow: 0px 1px 2px rgba(16, 24, 40, 0.05);
}

.btn.finish-step:hover {
  background-color: #1B5AFF;
}

.step-indicator {
  display: flex;
  gap: 8px;
  align-items: center;
  justify-content: center;
  width: 100%;
}

.step {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background-color: #D0D5DD;
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: "SF Pro Display", sans-serif;
  font-size: 14px;
  font-weight: 600;
  color: #FFFFFF;
}

.step.active {
  background-color: #1B5AFF;
}

.step.current {
  background-color: #1B5AFF;
  color: #FFFFFF;
}

.step-content {
  line-height: 1;
}
</style>