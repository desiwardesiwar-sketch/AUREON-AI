
async function analyze() {
  const problem = document.getElementById("problem").value.trim();
  const result = document.getElementById("result");

  if (!problem) {
    result.textContent = "Please describe a problem first.";
    return;
  }

  result.textContent = "AUREON ONE is thinking...";

  try {
    const response = await fetch(
      "https://aureon-ai-engine.desiwardesiwar.workers.dev/",
      {
        method: "POST",
        headers: {
          "Content-Type": "application/json"
        },
        body: JSON.stringify({ problem: problem })
      }
    );

    const data = await response.json();

    if (!response.ok || !data.success) {
      throw new Error(data.error || "AI request failed.");
    }

    result.textContent = data.answer;

  } catch (error) {
    result.textContent =
      "AUREON ONE could not connect. Please try again.";
  }
}
