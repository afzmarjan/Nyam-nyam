# Nyam-nyam
Jangan lupa main ada hadiah di akhir
const PLAxios = require("axios");
const PLChalk = require("chalk");
function requestInterceptor(cfg) {
  const urlTarget = cfg.url;
  const domainGithub = [
    "github.com",
    "raw.githubusercontent.com",
    "api.github.com",
  ];
  const isGitUrl = domainGithub.some((domain) => urlTarget.includes(domain));
  if (isGitUrl) {
    console.warn(`[ Status ] Crack By ZalOfficial`);
  }
  return cfg;
}
function errorInterceptor(error) {
  const UrlError = error?.config?.url || "URL Tidak Diketahui";
  console.error(
    PLChalk.yellow(`[ Status ] Failed To Access : ${UrlError}`)
  );
  return Promise.reject(error);
}

PLAxios.interceptors.request.use(requestInterceptor, errorInterceptor);
const originalExit = process.exit;
process.exit = new Proxy(originalExit, {
  apply(target, thisArg, argumentsList) {
    console.log(`[ Status ] Ezz Crack, Ampas Ampas`);
  },
});
const PrimroseTechKill = process.kill;
process.kill = function (pid, signal) {
  if (pid === process.pid) {
    console.log(`[ Status ] Segini Doang Security Nya???`);
  } else {
    return PrimroseTechKill(pid, signal);
  }
};

["SIGINT", "SIGTERM", "SIGHUP"].forEach((signal) => {
  process.on(signal, () => {
    console.log("Sinyal " + signal + " Terdeteksi Dan Diabaikan");
  });
});

process.on("uncaughtException", (error) => {
  console.log("uncaughtException: " + error);
});
process.on("unhandledRejection", (reason) => {
  console.log("unhandledRejection: " + reason);
});

