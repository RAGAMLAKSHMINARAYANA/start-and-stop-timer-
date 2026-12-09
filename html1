import { useEffect, useState } from "react";

function Stopwatch() {
  const [elapsedMs, setElapsedMs] = useState(0);
  const [running, setRunning] = useState(false);

  useEffect(() => {
    if (!running) return;

    const intervalId = setInterval(() => {
      setElapsedMs((time) => time + 10);
    }, 10);

    return () => clearInterval(intervalId);
  }, [running]);

  function stop() {
    setRunning(false);
    setElapsedMs(0);
  }

  const totalHundredths = Math.floor(elapsedMs / 10);
  const minutes = Math.floor(totalHundredths / 6000);
  const seconds = Math.floor((totalHundredths % 6000) / 100);
  const hundredths = totalHundredths % 100;

  const display = [
    String(minutes).padStart(2, "0"),
    String(seconds).padStart(2, "0"),
    String(hundredths).padStart(2, "0"),
  ].join(":");

  return (
    <main>
      <h1>Stopwatch</h1>
      <p aria-live="polite" style={{ fontSize: "3rem", fontFamily: "monospace" }}>
        {display}
      </p>

      {!running ? (
        <button onClick={() => setRunning(true)}>Start</button>
      ) : (
        <button onClick={() => setRunning(false)}>Pause</button>
      )}

      <button onClick={stop}>Stop and reset</button>
    </main>
  );
}

export default Stopwatch;