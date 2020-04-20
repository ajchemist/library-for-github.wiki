```clojure
(ns library-for-github.script.create
  (:require
   [clojure.java.shell :as jsh]
   [clojure.java.io :as jio]
   [clojure.string :as str]
   [clojure.tools.cli :as cli]
   [user.tools.deps.util.shell :refer [sh dosh *sh-dir*]]
   [clj-new.helpers :as helpers]
   [clj.new.library-for-github :refer :all]
   [library-for-github.github.alpha :as github]
   ))


(def cli-options
  [["-d" "--target-dir TARGET_DIR" "Target directory"
    :id :dir
    :default-fn (fn [{:keys [github-repository]}] (str (doto (jio/file (System/getProperty "user.dir") (name (keyword github-repository))) (jio/make-parents))))]
   ["-r" "--github-repository REPO" "Github repository symbol"
    :validate-fn [string? (complement str/blank?) #(number? (str/index-of % "/"))]]
   ["-a" "--basic-auth BASIC_AUTH" "Basic authentication token"
    :validate [#(number? (str/index-of % ":")) "Basic-auth string must be a \"user:password\""]]
   [nil "--clojars-username USERNAME" "Clojars username"]
   [nil "--clojars-password PASSWORD" "Clojars password"]
   [nil "--notifications-slack SLACK_SECURE" "Slack notifications token"]])


(defn sh-exit
  "Returns a map of jsh/sh return"
  [{:keys [exit out] :as sh-return}]
  (println out)
  (when-not (zero? exit)
    (throw (ex-info "Non-zero exit." sh-return)))
  sh-return)


(defn ssh-keygen
  [target key-title]
  (jio/make-parents target)
  (sh-exit (jsh/sh "ssh-keygen" "-t" "ecdsa" "-b" "521" "-N" "\"\"" "-C" key-title "-f" (str target) :in "y")))


(defn create
  [{:keys
    [dir
     basic-auth
     github-repository
     clojars-username
     clojars-password
     notifications-slack]
    :as options}]
  (let [[owner repo]  (str/split github-repository #"/" 2)
        ssh-key-title (str "DEPLOY KEY: https://travis-ci.org/" owner "/" repo)]
    ;; validate parsed-opts
    (jio/make-parents (jio/file dir ".ci"))
    (ssh-keygen (jio/file dir ".ci/deploy-key") ssh-key-title)
    (github/create-repo
      {:basic-auth  basic-auth
       :form-params {"name" repo}})
    (github/post-deploy-key
      {:basic-auth   basic-auth
       :github/owner owner
       :github/repo  repo
       :form-params  {"title"     ssh-key-title
                      "key"       (slurp (jio/file dir ".ci/deploy-key.pub"))
                      "read_only" false}})
    (binding [*sh-dir* dir]
      (when (string? clojars-username)
        (dosh "travis" "env" "--pro" "-r" github-repository "set" "CLOJARS_USERNAME" clojars-username))
      (when (string? clojars-password)
        (dosh "travis" "env" "--pro" "-r" github-repository "set" "CLOJARS_PASSWORD" clojars-password))
      (let [[_ encrypted-id] (re-find #"\$encrypted_([^\s]+?)_key" (:out (sh-exit (jsh/sh "travis" "encrypt-file" "--pro" "-r" github-repository (str (jio/file dir ".ci/deploy-key")) (str (jio/file dir ".ci/deploy-key.enc"))))))
            slack-secure     (when (string? notifications-slack)
                               (:out (sh-exit (jsh/sh "travis" "encrypt" "--pro" "-r" github-repository notifications-slack))))
            template-args    ["-f"
                              "-e" (str "encrypted-id=" encrypted-id)
                              "-e" (str "notifications-slack=" slack-secure)
                              "-o" (str dir)]]
        (helpers/create
          {:name     github-repository
           :template "library-for-github"
           :args     (cons "-?" template-args)})
        (helpers/create
          {:name     github-repository
           :template "library-for-github"
           :args     template-args})))))


(defn -main
  [& xs]
  (let [{:keys [options] :as parsed} (cli/parse-opts xs cli-options)]
    (create options)))


(comment
  (cli/parse-opts ["-r" "ajchemist/example" "-a" "asdf:asdf"] cli-options)


  (github/create-repo
    {:basic-auth  basic-auth
     :form-params {"name" repo-name}})

  (github/post-deploy-key
    {:basic-auth   basic-auth
     :github/owner owner-name
     :github/repo  repo-name
     :form-params  {"title"     ssh-key-title
                    "key"       (slurp "/tmp/.ci/deploy_key.pub")
                    "read_only" false}})


  (github/delete-repo
    {:basic-auth   basic-auth
     :github/owner owner-name
     :github/repo  repo-name})


  (with-out-str (dosh "travis" "encrypt" "--pro" "-r" "ajchemist/template" "abc:def"))
  (with-out-str (dosh "travis" "encrypt-file" "--pro" (str "/tmp/.ci/deploy_key") "-r" "ajchemist/test-repository"))


  (zero?(sh "ls"))
  )
```