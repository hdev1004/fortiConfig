<template>
  <div class="conf-viewer">
    <el-upload
      class="upload-area"
      :show-file-list="false"
      :before-upload="handleBeforeUpload"
      accept=".conf,.txt"
    >
      <div>
        <el-button type="primary">📁 conf 파일 업로드</el-button>
        <el-button type="success" @click.stop="downloadFile">
          💾 내보내기 (.conf)
        </el-button>
      </div>
    </el-upload>

    <div v-if="fileContent" class="file-content">
      <h3>📄 업로드된 conf 파일 내용</h3>
      <pre>{{ exportFile }}</pre>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from "vue";
import { ElMessage } from "element-plus";

const fileContent = ref("");
const fileLines = ref<string[]>([]);
const fileBlocks = ref<any>([]);
const fileHeader = ref<string[]>([]);
const exportFile = ref("");
const fileName = ref("processed.conf");

const stringMerge = () => {
  exportFile.value = "";
  for (const s of fileHeader.value) exportFile.value += s + "\n";
  for (const b of fileBlocks.value) exportFile.value += b.join("\n") + "\n";
};

const fileHandler = (lines: string[]) => {
  let blocks: string[] = [];
  let index = 0;
  for (const line of lines) {
    index++;
    if (index < 5) {
      fileHeader.value.push(line);
      continue;
    }
    if (line.startsWith("config ")) {
      blocks.push(line);
    } else if (line.startsWith("end")) {
      blocks.push(line);
      fileBlocks.value.push([...blocks]);
      blocks = [];
    } else {
      const trimmed = line.trim();
      if (trimmed.startsWith("set uuid") || trimmed.includes("set snmp-index"))
        continue;
      blocks.push(line);
    }
  }
  stringMerge();
};

const handleBeforeUpload = (file: File) => {
  if (!file.name.endsWith(".conf") && !file.name.endsWith(".txt")) {
    ElMessage.error("conf 또는 txt 파일만 업로드 가능합니다.");
    return false;
  }
  fileName.value = "processed_" + file.name;
  const reader = new FileReader();
  reader.onload = (e) => {
    fileContent.value = e.target?.result as string;
    fileLines.value = fileContent.value.split(/\r?\n/);
    fileHandler(fileLines.value);
  };
  reader.readAsText(file);
  return false;
};

const downloadFile = () => {
  const blob = new Blob([exportFile.value], { type: "text/plain" });
  const link = document.createElement("a");
  link.href = URL.createObjectURL(blob);
  link.download = fileName.value;
  link.click();
  URL.revokeObjectURL(link.href);
};
</script>

<style scoped>
.conf-viewer {
  max-width: 800px;
  margin: 30px auto;
}
.upload-area {
  margin-bottom: 20px;
}
.file-content {
  background: #1e1e1e;
  color: #d4d4d4;
  padding: 20px;
  border-radius: 6px;
  white-space: pre-wrap;
  word-break: break-all;
  font-family: "Consolas", "Courier New", monospace;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.15);
}
</style>
